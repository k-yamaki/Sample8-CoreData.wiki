# CoreDataを使って、データを保存、読み込みする方法
# 色々なデータの型をまとめて保存する方法
JSON形式にデータをまとめて保存します。
構造体をCodableに準拠させます。  
Codableに準拠させると、エンコード、デコードの処理を追加する必要があります。  
## エンコードの方法
エンコードする場合は、Codableに準拠させた構造体を引数にコールし、作成したデータをCoreDataのBinary型の項目に保存します。  
let encoded = try? JSONEncoder().encode(testData)
## デコードの方法
デコードする場合は、構造体の型とデータを指定してコールすると、その型でデータが取り出されます。  
let testData = try? JSONDecoder().decode(TestData.self, from: entity.data!)
