# TypeScript - as

## 1. 概要

as は、TypeScript において値の型を明示的に指定するための構文。
型アサーション（Type Assertion） と呼ばれ、TypeScript コンパイラに対して、ある値を指定した型として扱うように指示する。

```ts
const value = '123' as number;
```

型アサーションは型の解釈を変更するものであり、実行時の値を変換するものではない。
実際の値が文字列であっても、型アサーションによって数値に変換されるわけではない。

## 2. 基本構文

### 2.1 型アサーション

```ts
const value = expression as Type;
```

expression の型を Type として扱うように指定する。

```ts
const element = document.querySelector('#app') as HTMLDivElement;
```

document.querySelector() の戻り値は Element | null であるが、  
この例では HTMLDivElement として扱うように指定している。

### 2.2 as const

```ts
const value = expression as const;
```

値を可能な限り具体的なリテラル型として扱うように指定する。

```ts
const STATUS = {
  IDLE: 'idle',
  LOADING: 'loading',
  SUCCESS: 'success',
} as const;
```

この場合、各プロパティは string ではなく、それぞれの文字列リテラル型として推論される。
また、オブジェクトのプロパティには readonly が付与される。
