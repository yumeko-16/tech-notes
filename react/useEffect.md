# React - useEffect

## 1. 概要

主に、React の管理外にある処理をコンポーネントと連携させる場合に使用する。

以下のような場面で使用

- API からのデータ取得
- イベントリスナーの登録・解除
- タイマーの設定・解除
- DOM 操作などの外部ライブラリとの連携
- ブラウザ API との連携

コンポーネントのレンダリングそのものに必要な処理ではなく、レンダリング後に実行する副作用（Side Effect）を扱う。

## 2. 基本構文

```ts
import { useEffect } from 'react';

useEffect(() => {
  // 副作用を実行する処理

  return () => {
    // クリーンアップ処理（必要な場合）
  };
}, [依存配列]);
```

| 要素 | 説明 |
| -- | -- |
| Effect 関数 | 副作用を実行する処理 |
| Cleanup 関数 | 副作用の解除や後片付けを行う処理 |
| 依存配列 | 	Effect 関数を再実行する条件を指定する配列 |

## 3. 使用手順

### 3.1 useEffect をインポートする

```ts
import { useEffect } from 'react';
```

### 3.2 useEffect を記述する

```ts
useEffect(() => {
  console.log('コンポーネントがレンダリングされました');
}, []);
```

コンポーネント内で useEffect を呼び出し、副作用を実行する処理を記述する。  
この例では、コンポーネントの初回レンダリング後に処理が実行される。

### 3.3 依存配列を指定する

```ts
const [count, setCount] = useState(0);

useEffect(() => {
  console.log(`Count: ${count}`);
}, [count]);
```

副作用の実行タイミングに応じて、依存配列を指定する。  
例えば、count の値が変更されたときに処理を実行する場合は、上記のように記述する。  
この例では、初回レンダリング後と count の値が変更された後に Effect 関数が実行される。

### 3.4 必要に応じてクリーンアップ処理を記述する

```ts
useEffect(() => {
  const handleResize = () => {
    console.log(window.innerWidth);
  };

  window.addEventListener('resize', handleResize);

  return () => {
    window.removeEventListener('resize', handleResize);
  };
}, []);
```

イベントリスナーやタイマーなど、登録した処理を解除する必要がある場合は、Effect 関数からクリーンアップ関数を返す。
