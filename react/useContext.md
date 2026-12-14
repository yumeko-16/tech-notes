# React - useContext

## 1. 概要

通常、親コンポーネントから子コンポーネントへデータを渡す場合は props を使用する。  
しかし、複数の階層にまたがって同じデータを渡す場合、各コンポーネントを経由して props を渡し続ける必要がある。  
このような問題を Props Drilling と呼ぶ。

useContext を使用すると、Context を通じてデータを共有できるため、中間のコンポーネントを経由せずに必要なデータを取得できる。

## 2. 基本構文

```ts
const value = useContext(SomeContext);
```

- `SomeContext`：createContext で作成した Context オブジェクト  
- `value`：最も近い上位の Provider から提供された値

## 3. 使用手順

### 3.1 Context を作成する

```ts
import { createContext } from 'react';

export const ThemeContext = createContext('light');
```

createContext を使用して Context オブジェクトを作成する。  
createContext の引数には、Provider が存在しない場合に使用されるデフォルト値を指定する。

### 3.2 Provider で値を提供する

```ts
import { ThemeContext } from './ThemeContext';

export function App() {
  return (
    <ThemeContext value="dark">
      <Page />
    </ThemeContext>
  );
}
```

Context の Provider でコンポーネントを囲み、value に共有する値を指定する。  
Provider の配下にあるコンポーネントから、Context の値を参照できるようになる。

### 3.3 useContext で値を取得する

```ts
import { useContext } from 'react';
import { ThemeContext } from './ThemeContext';

export function Page() {
  const theme = useContext(ThemeContext);

  return <div className={theme}>コンテンツ</div>;
}
```

useContext を使用して、上位の Provider から提供された値を取得する。  
この例では、theme に Provider で指定した 'dark' が格納される。
