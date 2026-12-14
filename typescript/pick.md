# TypeScript - Pick

## 1. 概要

Pick は、既存のオブジェクト型から指定したプロパティのみを抽出し、新しい型を作成するためのユーティリティ型。

## 2. 基本構文

```ts
Pick<Type, Keys>
```

- `Type`：元となるオブジェクト型
- `Keys`：抽出するプロパティ名のユニオン型

```ts
type User = {
  id: number;
  name: string;
  email: string;
  password: string;
};

type UserProfile = Pick<User, 'id' | 'name'>;

// {
//   id: number;
//   name: string;
// }
```
