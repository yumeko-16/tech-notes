# TypeScript - satisfies

## 1. 概要

satisfies は、式が特定の型を満たしていることを検証しながら、式本来の型推論を維持するための演算子。

## 2. 基本構文

```ts
type User = {
  name: string;
  age: number;
};

const user = {
  name: 'Taro',
  age: 25,
} satisfies User;
```

user は User 型との整合性が検証される。

## 3. 型注釈との違い

### 型注釈

```ts
type Config = {
  theme: string;
  debug: boolean;
};

const config: Config = {
  theme: 'dark',
  debug: false,
};
```

この場合、config は Config 型になる。  
そのため、config.theme は string として扱われる。

### satisfies

```ts
type Config = {
  theme: string;
  debug: boolean;
};

const config = {
  theme: 'dark',
  debug: false,
} satisfies Config;
```

この場合、config は式から推論された型を維持する。  
config.theme は 'dark' ではなく string、config.debug は boolean と推論される。  
satisfies は型をそのままリテラル型に固定する機能ではない。

## 4. as との違い

as は型アサーションであり、コンパイラに対して型を指定するための機能。

### as

```ts
type User = {
  name: string;
  age: number;
};

const user = {
  name: 'Taro',
} as User;
```

このコードは、age が存在しないが型アサーションとして認められる場合がある。

### satisfies

```ts
type User = {
  name: string;
  age: number;
};

const user = {
  name: 'Taro',
} satisfies User;
```

このコードは、age が不足しているため、コンパイルエラーになる。

## 使用例

### 1. オブジェクトのプロパティを厳密に検証する

```ts
type User = {
  name: string;
  age: number;
};

const user = {
  name: 'Taro',
  age: 25,
  // email: 'taro@example.com',
} satisfies User;
```

必要なプロパティの不足や、オブジェクトリテラルに指定した余分なプロパティを検出できる。

### Record と組み合わせる

```ts
type Colors = 'red' | 'green' | 'blue';

const colors = {
  red: '#ff0000',
  green: '#00ff00',
  blue: '#0000ff',
} satisfies Record<Colors, string>;
```

```ts
colors.red;
colors.green;
```

上記のようにアクセス。  
キーの不足や、指定したキー以外の余分なキーも検出できる。
