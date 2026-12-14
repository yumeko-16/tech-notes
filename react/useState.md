# React - useState

## 1. 概要

コンポーネント内で管理する値を保持し、その値を更新することでコンポーネントを再レンダリングできる。

以下のような場面で使用

- ボタンのクリックによるカウント数の管理
- メニューの開閉状態の管理
- フォームの入力値の管理
- タブやアコーディオンの選択状態の管理

useState で管理する状態は、コンポーネントの再レンダリング後も保持される。  
状態を更新すると React がコンポーネントを再レンダリングし、更新された状態をもとに UI を再描画する。

## 2. 基本構文

```ts
import { useState } from 'react';

const [state, setState] = useState(initialState);
```

| 要素 | 説明 |
| -- | -- |
| state | 現在の状態を保持する変数 |
| setState | 状態を更新するための関数 |
| initialState | 初期状態として設定する値 |

### 2.1 初期値の指定

文字列・数値・真偽値・配列・オブジェクトなどの値を指定できる。

```ts
const [count, setCount] = useState(0);
const [name, setName] = useState('');
const [isOpen, setIsOpen] = useState(false);
```

### 2.2 状態の更新

```ts
setCount(10);
```

状態を更新するには、setState を使用する。
更新後、React がコンポーネントを再レンダリング。

## 3. 使用手順

```ts
import { useState } from 'react';

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>現在のカウント：{count}</p>

      <button onClick={() => setCount((prev) => prev + 1)}>
        カウントアップ
      </button>

      <button onClick={() => setCount(0)}>
        リセット
      </button>
    </div>
  );
}
```

### 3.1 useState をインポートする

```ts
import { useState } from 'react';
```

React から useState をインポートする。

### 3.2 状態と更新関数を定義する

```ts
export function Counter() {
  const [count, setCount] = useState(0);

  return (
    // ...
  );
}
```

コンポーネント内で useState を呼び出し、初期値を指定する。  
この例では、count の初期値を 0 に設定。

### 3.3 状態を JSX に反映する

```ts
<p>現在のカウント：{count}</p>
```

定義した状態を JSX 内で使用する。  
count の値が更新されると、再レンダリングによって表示内容も更新される。

### 3.4 イベントを通じて状態を更新する

```ts
<button onClick={() => setCount((prev) => prev + 1)}>
  カウントアップ
</button>
```

ボタンのクリックイベントなどから、更新関数を呼び出す。
