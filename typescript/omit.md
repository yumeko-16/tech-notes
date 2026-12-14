# TypeScript - Omit

## 1. 概要

Omit は、既存のオブジェクト型から指定したプロパティを除外し、新しい型を作成するためのユーティリティ型。
元の型を変更せずに、一部のプロパティを除いた型を定義できる。

## 2. 基本構文

```ts
Omit<Type, Keys>
```

- `Type`：元となるオブジェクト型
- `Keys`：除外するプロパティ名のユニオン型

```ts
type User = {
  id: number;
  name: string;
  email: string;
  password: string;
};

type PublicUser = Omit<User, 'password'>;

// {
//   id: number;
//   name: string;
//   email: string;
// }
```
