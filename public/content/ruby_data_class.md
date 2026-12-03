---
title: RubyのDataをうまく使えていなかった実装を振り返る
date: 2026/12/4
tags: ["Ruby"]
---

この記事は[Ruby Advent Calendar 2026](https://qiita.com/advent-calendar/2026/ruby) の4日目の記事です。

---

Rubyには値オブジェクトの定義に利用できるDataクラスがあります。

https://docs.ruby-lang.org/ja/latest/class/Data.html

日頃の開発では、Railsアプリケーションの規模が大きくなるにつれて値オブジェクトを使う場面が増えてきました。一方で、実装内容に違和感を覚えることもあり、値オブジェクトを本当の意味で使いこなせていないとも感じています。

そこで本記事では、違和感を覚えた実装を3つ振り返り、それぞれ何が問題だったのか、どうすべきだったのかを考えていきます。各例の冒頭ではまずコードだけを示すので、よければ一緒にどこに違和感があるかを考えながら読んでみてください。

なお、例として示すコードは実際のアプリケーションのものではなく、説明のために簡略化したサンプルコードです。値オブジェクト有識者の方がいれば、感想や反論をX等でフィードバックしてくださると嬉しいです。

## 違和感1

住所を表す値オブジェクトです。

```rb
Prefecture = Struct.new(:code, :name)
Address = Data.define(:prefecture, :city)

prefecture = Prefecture.new(code: 13, name: "東京都")
address = Address.new(prefecture:, city: "千代田区")
```

### 何が問題だったか

値ではなく、状態が変わることを前提とした可変なオブジェクトを持っています。

`Data` にはセッターが定義されておらず、インスタンス自体も `freeze` されているので、`address.city = "港区"` のように属性を差し替えることはできません。この意味で `Data` オブジェクトそのものは不変です。しかし `freeze` は浅いもので、属性として持っているオブジェクトの中身までは凍結されません。

この例では `prefecture` に `Struct` を持たせているため、外から都道府県を書き換えると、`address` 自体には手を加えていないのに、住所としての値が変わってしまいます。

```rb
other = address.with(prefecture: prefecture.dup)
address == other # => true

prefecture.name = "大阪府"

address.prefecture.name # => "大阪府"
address == other        # => false
```

直前まで等価だった `address` と `other` が、`address` に触れていないにもかかわらず等価でなくなっています。

値オブジェクトは「生成された時点の値で等価性が決まり、それが変わらない」ことが前提です。値が途中で変わってしまうと、Hashのキーに使ったり、比較結果をキャッシュしたりしたときに思わぬ不具合につながります。

### どうすべきだったか

`Prefecture` をそのまま持たせるのではなく、住所に必要な値だけを取り出して持たせます。

```rb
Prefecture = Struct.new(:code, :name)
Address = Data.define(:prefecture_code, :prefecture_name, :city) do
  def self.from(prefecture:, city:)
    new(prefecture_code: prefecture.code, prefecture_name: prefecture.name, city:)
  end
end

prefecture = Prefecture.new(code: 13, name: "東京都")
address = Address.from(prefecture:, city: "千代田区")

prefecture.name = "大阪府"

address.prefecture_name # => "東京都"
```

`Address` が持つのは `Integer` や `String` といった値だけになるので、外からの変更に引きずられて値が変わることはなくなり、等価性も都道府県コード、都道府県名、市区町村という値で決まるようになります。また、`Address` が都道府県のどの情報に依存しているかも明確になります。

なお、`String` も `<<` などの破壊的メソッドで書き換えられるので、厳密には不変性は浅いままです。ただ、`Struct` と違って `String` は破壊的メソッドを使わない限り値として振る舞います。少なくとも、状態が変わることを前提としたオブジェクトを持たせないことが重要だと考えています。

## 違和感2

メールアドレスを表す値オブジェクトです。

```rb
EmailAddress = Data.define(:value) do
  def domain = value.split("@").last

  def send_verification
    VerificationMailer.with(email: value).verify.deliver_later
  end
end

email = EmailAddress.new(value: "foo@example.com")
email.domain            # => "example.com"
email.send_verification # 確認メールが送信される
```

### 何が問題だったか

メソッドに副作用があります。

`domain` は値から導かれるものを返すだけですが、`send_verification` はメールの送信という外部への作用を持っています。値オブジェクト自身の状態は変えていないので一見問題なさそうですが、値オブジェクトのメソッドは副作用のない関数であることが望ましいです。

副作用を持ったメソッドがあると、値オブジェクトが「いつ」「どうやって」メールを送るかという関心まで抱えることになります。送信するメールの種類が増えたり、送信前に条件を確認したくなったりするたびに値オブジェクトを変更することになり、値を表現するという本来の責務からはみ出してしまいます。

また、値オブジェクトはあちこちで気軽に生成されて受け渡されるものです。そうしたオブジェクトがメールを送信できてしまうと、どこで副作用が起きているのかを追いにくくなりますし、テストでもMailerの準備が必要になります。

### どうすべきだったか

値オブジェクトは値から導かれるものを返すところまでにとどめ、メールの送信は呼び出し側の責務にします。

```rb
EmailAddress = Data.define(:value) do
  def domain = value.split("@").last
end

email = EmailAddress.new(value: "foo@example.com")
VerificationMailer.with(email: email.value).verify.deliver_later
```

こうしておけば、メールの送信はサービスやコントローラーなど副作用を扱う場所に集まり、値オブジェクトのテストも戻り値を比較するだけで済みます。

## 違和感3

金額を表す値オブジェクトです。

```rb
Money = Data.define(:amount, :currency) do
  def +(other)
    raise ArgumentError, "currency mismatch" unless currency == other.currency

    amount + other.amount
  end
end

price = Money.new(amount: 1_000, currency: "JPY")
fee   = Money.new(amount: 200, currency: "JPY")
tax   = Money.new(amount: 120, currency: "JPY")

price + fee # => 1200
```

### 何が問題だったか

操作の閉包を満たしていません。

操作の閉包とは、操作のレシーバと引数、戻り値をすべて同じ型にそろえるものです。例えば `Integer + Integer` が `Integer` を返すように、操作の結果が同じ型に閉じていると、他の概念への依存が増えず、結果に対してさらに同じ操作を組み合わせられるようになります。

実は、さらに `tax` まで足そうとすると例外になります。

```rb
price + fee + tax # TypeError: Money can't be coerced into Integer
```

`Money#+` は `Money` を受け取っているのに `Integer` を返しています。そのため `price + fee` の結果は `Integer` になり、続けて `+ tax` しようとしたところで `Integer#+` に `Money` を渡すことになってしまいます。このように操作をつなげられず、呼び出し側で `Money.new` し直す必要があります。また、戻り値からは通貨の情報が失われているので、せっかく `+` で通貨の不一致を防いでいても、その後の計算では通貨を取り違える余地が生まれてしまいます。

### どうすべきだったか

`Money` 同士の操作は `Money` を返すようにします。

```rb
Money = Data.define(:amount, :currency) do
  def +(other)
    raise ArgumentError, "currency mismatch" unless currency == other.currency

    with(amount: amount + other.amount)
  end
end

price = Money.new(amount: 1_000, currency: "JPY")
fee   = Money.new(amount: 200, currency: "JPY")
tax   = Money.new(amount: 120, currency: "JPY")

price + fee       # => #<data Money amount=1200, currency="JPY">
price + fee + tax # => #<data Money amount=1320, currency="JPY">
```

`Money#+` が `Money` を返すので、結果に対してさらに `Money` の操作をつなげられますし、通貨の情報も最後まで保たれます。

## まとめ

振り返ってみると、どの例も実装が「値オブジェクトとしての性質」のどれかを満たしていなかったことが違和感の正体でした。

- 違和感1: 不変性（状態が変わることを前提としたオブジェクトを値として持たせない）
- 違和感2: 副作用のないメソッド（外部への作用は呼び出し側の責務）
- 違和感3: 操作の閉包（操作の結果を同じ型に閉じる）

いずれもドメイン駆動設計で値オブジェクトに求められる性質として挙げられているものです。

`Data` を使えば値オブジェクトらしいものは簡単に作れますが、`Data` で定義したからといって値オブジェクトとしての性質が保証されるわけではありません。値オブジェクトを定義するときは、これらの性質を満たしているかを意識していきたいと思います。
