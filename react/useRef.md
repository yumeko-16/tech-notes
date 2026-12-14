# React - useRef

## 1. 概要

DOM 要素へのアクセスや、レンダーに影響しない値の保持に使用する。

- DOM 要素へのアクセス：入力欄へのフォーカスやスクロール位置の操作など。
- 値の保持：タイマー ID、前回の値、インスタンスなど、レンダー間で保持したい値の管理。
- 再レンダーを伴わない値の更新：画面表示に影響しない値を保持・更新する。

## 2. 基本構文

```ts
import { useRef } from 'react';

const ref = useRef(initialValue);
```

useRef は初期値を引数に受け取り、current プロパティを持つオブジェクトを返す。

```ts
const ref = useRef(0);

ref.current = 1;
```

- `initialValue`：ref.current の初期値。
- `ref.current`：保持している値。読み取り・書き換えが可能。

## 3. 使用手順

```ts
import { useRef } from 'react';

export function SearchForm() {
  const inputRef = useRef<HTMLInputElement>(null);

  function handleClick() {
    inputRef.current?.focus();
  }

  return (
    <>
      <input ref={inputRef} type="text" />
      <button onClick={handleClick}>フォーカス</button>
    </>
  );
}
```

useRef を JSX の ref 属性に渡すことで、DOM 要素を参照できる。

- 初期値には null を指定する。
- TypeScript では HTMLInputElement など、参照する DOM 要素の型を指定する。
- DOM 要素への参照は、DOM がマウントされた後に ref.current に設定される。
- ?.（オプショナルチェーン）を使用することで、null の場合にエラーが発生するのを防げる。
