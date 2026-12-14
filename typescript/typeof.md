# TypeScript - typeof

## 1. 概要

typeof は、変数や定数などの値から、その値が持つ型を取得するための演算子。

## 2. 基本構文

### 2.1 型の取得

```ts
const user = {
  name: 'Taro',
  age: 30,
};

type User = typeof user;
```

上記の User は、次のような型として扱われる。

```ts
type User = {
  name: string;
  age: number;
};
```

### 2.2 関数の型の取得

```ts
function getUser() {
  return {
    name: 'Taro',
    age: 30,
  };
}

type User = typeof getUser;
```

関数そのものの型を取得する。

```ts
type User = ReturnType<typeof getUser>;
```

戻り値の型だけを取得したい場合は、ReturnType と組み合わせる。

### 2.3 オブジェクトのプロパティへのアクセス

```ts
const user = {
  name: 'Taro',
  age: 30,
};

type UserName = (typeof user)['name'];
```

typeof とインデックスアクセス型を組み合わせることで、特定のプロパティの型を取得できる。
この場合、UserName は string になる。
