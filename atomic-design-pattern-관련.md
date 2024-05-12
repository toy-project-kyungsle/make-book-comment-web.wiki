## 🔥 빠른 결론

1. 폴더 정리와 재사용성을 위해 디자인 패턴들을 분석하고 고민한 후, 아토믹 디자인 패턴을 적용했습니다.
2. 아토믹 디자인 패턴을 통해 리팩토링 후를 기준으로 **18개의 컴포넌트가 52개 파일에서 총 104번 재사용**되고 있습니다.
3. 다만, CSS가 너무 분산되어 있으며, molecules는 재사용에 매우 유용하다고 생각하는데에 비해 atom의 효율성을 모르겠습니다.

atomic design은 재사용성을 높이기는 하지만 현재 프로젝트에서 효율적인지는 잘 모르겠습니다. 오히려 매우 규모가 큰 프로젝트나, 재사용할 컴포넌트 단위가 많은 프로젝트에서 적합하다고 생각합니다. 이를 통해 컴포넌트 디자인은 개발 결과물에 대한 어느 정도의 예상을 가지고 진행해야 하는 것입을 깨달았습니다.

기업 단위의 프로젝트를 짜는 것이 아니라면, **pages라는 컴포넌트 폴더와 재사용할 컴포넌트들이 모여있는 utils 폴더만 있어도 괜찮다고 생각**합니다. 이 때의 배움으로, 규모가 작은 프로젝트의 디자인 패턴은 [이 프로젝트](https://github.com/keinn51/Together42_web)에서의 디자인 패턴을 참고하는게 좋습니다. [이런 부분](https://github.com/keinn51/Together42_web/wiki/%ED%8F%B4%EB%8D%94%EA%B5%AC%EC%A1%B0#atomic-design-pattern-%EB%B3%B4%EB%8B%A4-%EB%82%98%EC%9D%80-%EC%A0%90)이 더 나은 느낌을 받았습니다.

## 😂 적용 전의 폴더 상태

그 동안 여러 공부 사이트에서 수업을 듣고 가르쳐주는 대로만 컴포넌트 구조를 짰었습니다. 그런데 이제 개인 프로젝트를 하기 시작하면서, **수업에서 사용하던 컴포넌트 구조가, 페이지가 늘어날수록 폴더의 수가 많아져 지저분해지고, 재사용성이 전혀 없었습니다.** 현재 디렉토리 구조는 다음과 같습니다. 또한 적용 결과에서 다루는 대부분의 코드들은 [이 커밋](https://github.com/keinn51/Book_Comment_Web/commit/73aba1451fefdee3c37993aa765a9c3ad5016e32)에서 가져온 것입니다. 부분적으로 업데이트를 할 것이나, 이 커밋을 기반으로 이해하시는 것이 좋습니다.

<details>

<summary>directory tree</summary>

```powershell
TS_Sass
├── README.md
├── index.html
├── package-lock.json
├── package.json
├── src
│   ├── app.tsx
│   ├── atom
│   │   ├── CategoryList.ts
│   │   └── FbaseAuth.ts
│   ├── client.tsx
│   ├── components
│   │   ├── Auth
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── AuthSocialLogin
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── AuthTextArea
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── DetailComment
│   │   │   ├── index.tsx
│   │   │   └── styles.tsx
│   │   ├── DetailLetters
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── Footer
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── Header
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── Loading
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── MainSearch
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── MyBookImg
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── MyInfo
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── MybooksSlider
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── SearchRender
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── SliderModal
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   └── SliderTopBox
│   │       ├── index.tsx
│   │       └── styles.ts
│   ├── hooks
│   │   └── useinput.ts
│   ├── index.html
│   ├── router
│   │   ├── DetailPage
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── MainPage
│   │   │   └── index.tsx
│   │   └── Search
│   │       ├── index.tsx
│   │       └── styles.ts
│   └── utils
│       ├── DeleteSameElem.ts
│       ├── GetDate.ts
│       ├── GetDetailedName.ts
│       ├── fbase.ts
│       └── types.ts
├── tsconfig.json
└── webpack.config.ts
```

</details>

<br/>

잘못 된 부분이 많~이 보입니다. 먼저 현재 디렉토리를 설명합니다.

- atom

recoil을 사용하면서, 전역적으로 상태관리를 해주는 컴포넌트 및, 전역 스코프로 정의하기 위한 객체가 위치합니다. 현재에는 category 에 대한 list 객체와 firebase login상태를 알려주는 상태관리 컴포넌트가 존재합니다. (사실 atom이라는 폴더 이름을 사용하는 것도 )

- components

페이지에서 사용하는 modal이나 배너, 버튼 등 다양한 기능을 가진 컴포넌트들이 위치합니다. 사실상 router가 아닌 컴포넌트들은 모두 이 곳에 존재한다고 보시면 됩니다. 

- hooks

자체적으로 만든 hook이 위치하는 곳입니다. 지금은 useState에 onChange 기능을 추가시킨 useInput이라는 hook만이 존재합니다. 사실상 거의 쓰이지 않는 곳입니다.

- router

엔드포인트로 구분되어 렌더링되는 페이지들을 모아놓았습니다. 메인페이지, 검색 페이지, 결과 페이지가 존재합니다.

- utils

컴포넌트에서 사용하는 간단한 함수들과 type에 대한 객체를 모아둔 곳입니다.


## 🕵️‍ 현재 디렉토리의 문제점 분석

세부적으로 디렉토리를 분석해봤을 때 문제점이 여럿 발생했습니다. 일단 차근차근 정리를 해봅니다.

1. atom이라는 디렉토리 이름부터 잘못입니다. 차라리 global 이라고 했으면 어땠을까 싶습니다. 또한 이 디렉토리에서 list 객체는 util로 보내고, recoil은 redux로 교체하는 것이 좋다고 생각했습니다.
2. hooks라는 디렉토리는 거의 사용하지 않습니다. 자체적으로 hook을 만들지를 않고 있으며, 수업에서 가르쳐준 useInput이라는 hook만 사용하고 있습니다. 더 hook을 만들거나 아예 이 디렉토리를 삭제해야 합니다. 혹은 utils와 결합하는 방식도 있겠군요.
3. component 디렉토리는 너무 많고 산만한 디렉토리들이 있습니다. Auth에 관련한 디렉토리가 세 개, slider 관련한 디렉토리가 세 개 있기 때문에 전혀 구조화되어 있다는 느낌이 없습니다.


## 🖥 대신 적용할 수 있는 디자인 패턴 찾아보기

### 후보1 : Presentational and Container Component Pattern

이 디자인 패턴에 대해서 혼자 분석하고 고민해보았습니다. 이를 블로그에 잘 담아두었죠. 

[https://basemenks.tistory.com/313](https://basemenks.tistory.com/313)

이 디자인 패턴이 핵심은, 디자인의 처리 부분과 디자인의 출력 부분을 나누는 것입니다. 그런데 이 디자인 패턴은 결국 Hook을 사용하면 굳이 나누지 않아도 이를 해결해줄 수 있습니다. Hook에서 비슷한 데이터 처리를 함수로 만들어주면 되기 때문입니다. 이는 블로그에 상세히 기술해놨습니다. 

여기서 얻은 아이디어는, Custom Hook을 다수 사용해서 데이터처리 부분을 다른 컴포넌트에 지정해두는 것이, 데이터 수정 및 출력 과정에서 편할 것 같다는 생각입니다. 데이터를 수정하려면 Custom Hooks로 가서 수정을 하면 되기 때문에 수정이 편하겠지요!

### 후보2 : atomic design pattern

[https://ui.toast.com/weekly-pick/ko_20200213](https://ui.toast.com/weekly-pick/ko_20200213)

[https://zoomkoding.github.io/디자인패턴/우아한테크캠프/2020/07/09/atomic-design-pattern.html](https://zoomkoding.github.io/%EB%94%94%EC%9E%90%EC%9D%B8%ED%8C%A8%ED%84%B4/%EC%9A%B0%EC%95%84%ED%95%9C%ED%85%8C%ED%81%AC%EC%BA%A0%ED%94%84/2020/07/09/atomic-design-pattern.html)

제가 정리한 것은 아니지만 atomic design pattern 에 대한 개념 글들이 워낙 훌륭한 것들이 많이 나와서 개념을 그대로 볼 수 있습니다. 아토믹 디자인의 가장 큰 장점이라고 한다면 무엇보다, 컴포넌트를 재사용하기가 쉽습니다. atom 별로 코드를 잘라놓기 때문에 이를 다시 다른 컴포넌트에서 가져다가 쓰기가 쉽지요. 컴포넌트 재사용성이 낮은 제 프로젝트 특성상 필요한 부분이라고 생각했습니다. 

다만 단점은, atomic design에서 원자와 분자, 유기체 사이의 css 를 공유하기가 까다롭기 때문에 미디어쿼리를 사용하기가 어려울 수 있습니다. 이는 flex와 grid를 애용하며 사용해야 함을 나타내지요.

### 후보3 : custom design

당연히 custom으로 직접 만들어볼까 하는 생각도 가졌습니다. 아무래도 모든 사람들이 자신의 프로젝트가 다르기 때문에 저에게 딱 맞는 디자인 패턴을 찾기가 매우 어렵다고 생각했기 때문입니다. 따라서 제 프로젝트에 맞는 디자인 패턴이 무엇일까 많은 고민을 해보았습니다.

먼저 제 프로젝트 안의 컴포넌트 특징은, 용도에 따라 큰 틀로 구분할 수 있는 단위가 있다는 것입니다.
    
<details>

<summary>component 폴더 구성</summary>

 ```powershell
 components
 ├── Auth
 │   ├── index.tsx
 │   └── styles.ts
 ├── AuthSocialLogin
 │   ├── index.tsx
 │   └── styles.ts
 ├── AuthTextArea
 │   ├── index.tsx
 │   └── styles.ts
 ├── DetailComment
 │   ├── index.tsx
 │   └── styles.tsx
 ├── DetailLetters
 │   ├── index.tsx
 │   └── styles.ts
 ├── Footer
 │   ├── index.tsx
 │   └── styles.ts
 ├── Header
 │   ├── index.tsx
 │   └── styles.ts
 ├── Loading
 │   ├── index.tsx
 │   └── styles.ts
 ├── MainSearch
 │   ├── index.tsx
 │   └── styles.ts
 ├── MyBookImg
 │   ├── index.tsx
 │   └── styles.ts
 ├── MyInfo
 │   ├── index.tsx
 │   └── styles.ts
 ├── MybooksSlider
 │   ├── index.tsx
 │   └── styles.ts
 ├── SearchRender
 │   ├── index.tsx
 │   └── styles.ts
 ├── SliderModal
 │   ├── index.tsx
 │   └── styles.ts
 └── SliderTopBox
     ├── index.tsx
     └── styles.ts
 ```

</details>

<br/>
    

이를 자세히 보면 로그인을 담당하는 Auth, Detailpage에서 쓰이는 Detail... 폴더들, Slider에서 쓰이는 폴더 등으로 묶을 수 있다고 생각했습니다. 따라서 제가 생각한 component 폴더 구성은 아래와 같습니다.

```powershell
├── Auth
│   ├── AuthSosialLogin
│   └── AuthTextArea
├── DetailPage
├── Footer
├── Header
└── Slider
```

이런 식으로 구성을 한다면 괜찮지 않을까 생각했지만, 이 방법의 큰 문제점이 있습니다. 이는 “컴포넌트 재사용"이 힘들다는 것입니다. AuthTextArea 는 단지 Auth을 위해서 존재할 뿐 이를 다른 컴포넌트에서 textarea로 재사용할 수 없지요. 

## 📝 선택한 방법

component의 요소들을 atomic design으로 한 후, Hooks를 이용해 데이터 처리 부분을 따로 나누어 주는 디렉토리 구조를 선택했습니다.

css는 상위에서 하위로 mode를 전달한 다음, 하위 컴포넌트에서 모드에 따라 css를 나누어주는 것이 좋은 듯합니다. → 나중에 아예 styles라는 폴더로 묶어버릴 수도 있을 것 같습니다.


## ✅ 리팩토링 결과

이를 통해서 리팩토링을 진행했습니다. 그 결과 다음 폴더구조를 가진 새로운 폴더 구조가 탄생했습니다. (아래 코드는 계속해서 업데이트 될 것입니다.) 리팩토링 직후 폴더 구조는 [해당 커밋](https://github.com/keinn51/Book_Comment_Web/commit/73aba1451fefdee3c37993aa765a9c3ad5016e32)을 참고합니다.

<details>

<summary>directory tree</summary>

```bash
├── atoms
│   ├── Anchor
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── Button
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── Image
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── Input
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── Paragraph
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── Span
│   │   ├── index.tsx
│   │   └── styles.ts
│   └── TextArea
│       ├── index.tsx
│       └── styles.ts
├── molecules
│   ├── ButtonBox
│   │   └── index.tsx
│   ├── ImageBox
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── ImgWrapper
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── InputBox
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── InputButton
│   │   ├── index.tsx
│   │   └── styles.tsx
│   ├── LinkBox
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── SocialLogin
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── SpanBox
│   │   ├── index.tsx
│   │   └── styles.ts
│   ├── SubmitForm
│   │   ├── index.tsx
│   │   └── styles.ts
│   └── Textareas
│       ├── index.tsx
│       └── styles.ts
├── organisms
│   ├── BookDetail
│   │   ├── Comments
│   │   │   ├── index.tsx
│   │   │   └── styles.tsx
│   │   └── Letters
│   │       └── index.tsx
│   ├── Main
│   │   ├── Footer
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── Header
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── Information
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── Search
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   └── Slider
│   │       ├── Modal
│   │       │   ├── index.tsx
│   │       │   └── styles.ts
│   │       ├── TopBox
│   │       │   ├── index.tsx
│   │       │   └── styles.ts
│   │       ├── Viewer
│   │       │   ├── index.tsx
│   │       │   └── styles.ts
│   │       ├── index.tsx
│   │       └── styles.ts
│   ├── Others
│   │   ├── Auth
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   └── Loading
│   │       ├── index.tsx
│   │       └── styles.ts
│   └── Search
│       └── BookBoxes
│           ├── index.tsx
│           └── styles.ts
└── pages
    ├── BookDetail
    │   ├── index.tsx
    │   └── styles.ts
    ├── Main
    │   └── index.tsx
    └── Search
        ├── index.tsx
        └── styles.ts
```

</details>

<br/>

- components > atom

먼저 atom은 나눌 수 없는 가장 작은 단위입니다. Image, Anchor, Paragraph 등 다양하게 만들었습니다. 이들을 만들어주면서 코드 길이에 대한 이득보다, 해당 태그들의 styles를 한 데 모을 수 있다는 장점을 느꼈습니다. 추후에 styles에 대한 폴더만을 따로 만들 수 도 있다는 생각이 들었습니다.

- components > molecules

분자단위를 뜻하면서, “재사용 가능하며" 원자 및 분자로 이루어진 집합이라고 정의했습니다. organism 과 헷갈릴 수 있는 단위입니다.

- components > organism

유기체 단위를 뜻하며 역시 원자와 분자로 이루어져 있습니다.  molecules와의 가장 큰 차이점은, molecules은 재사용 가능하다는 것과, organism 은 그 자체로 어떤 기능을 위해 존재한다는 것입니다. 

### molecules과 organism의 차이

- molecules은 재사용 가능합니다.
- organism은 그 자체로 사용자에게 보여지는, 특정 기능을 하는 단위입니다.

molecules이 코드 재사용을 위해서 묶어놓은 단위라면, organism은 기능으로 묶은 단위입니다. molecules 의 하나의 예는 SpanBox입니다. div와 span으로 이루어진 이 코드는, span을 묶어놓은 div 코드라는 것 이외에는 의미가 없습니다.

<details>

<summary>SpanBox</summary>

```jsx
import Span from '@components/atoms/Span';
import React from 'react';
import { Wrapper } from './styles';

interface Props {
  className: string;
  firstChild: any;
  secondChild?: any;
  thirdChild?: any;
  secondVisible?: boolean;
  thirdVisible?: boolean;
  divOnClick?: (e: any) => void;
  fisrtOnClick?: (e: any) => void;
  secondOnClick?: (e: any) => void;
  thirdOnClick?: (e: any) => void;
  children?: any;
}

function SpanBox(props: Props) {
  const {
    className,
    firstChild,
    secondChild,
    thirdChild,
    secondVisible = false,
    thirdVisible = false,
    divOnClick = null,
    fisrtOnClick = null,
    secondOnClick = null,
    thirdOnClick = null,
    children,
  } = props;
  return (
    <Wrapper data-mode={className} onClick={divOnClick}>
      <Span className={className + 'First'} onClick={fisrtOnClick}>
        {firstChild}
      </Span>
      <Span className={className + 'Second'} onClick={secondOnClick} visibility={secondVisible}>
        {secondChild}
      </Span>
      <Span className={className + 'Third'} onClick={thirdOnClick} visibility={thirdVisible}>
        {thirdChild}
      </Span>
      {children}
    </Wrapper>
  );
}

export default SpanBox;
```

</details>

<br/>

그러나  organism은 페이지에서 어떤 기능을 합니다. Header를 예로 들자면, Header 는 정말 사용자에게 보여지는 그대로의 컴포넌트를 나타내며, 이는 페이지에서 Header 역할을 합니다.

<details>

<summary>Header</summary>

```jsx
import React from 'react';
import { Link } from 'react-router-dom';
import { Wrapper, LeftSection, RightSection } from './styles';
import { connect } from 'react-redux';
import Paragraph from '@components/atoms/Paragraph';
import SearchAuthForm from '@components/molecules/InputButton';
import { reduxState } from '@utils/objects/types';
import useAuthClick from '@hooks/reuUsable/useAuthClick';

function Header({ isLoggedIn }) {
  const [onClickLogin, onClickLogout] = useAuthClick();

  return (
    <Wrapper>
      <LeftSection>
        <Link to={`/`}>Book Comment</Link>
      </LeftSection>
      <RightSection>
        <SearchAuthForm className="Header" />
        <div className="auth">
          {isLoggedIn ? (
            <Paragraph className="HeaderAuth" onClick={onClickLogout}>
              Logout
            </Paragraph>
          ) : (
            <Paragraph className="HeaderAuth" onClick={onClickLogin}>
              Login
            </Paragraph>
          )}
        </div>
      </RightSection>
    </Wrapper>
  );
}

function mapStateToProps(state: reduxState) {
  return { isLoggedIn: state['isLoggedIn'] };
}

export default connect(mapStateToProps)(Header);
```

</details>

<br/>

## 😼 리팩토링 장점

- 재사용 가능한 컴포넌트 생성 

아래의 내용들은 2.2 버젼의 [커밋](https://github.com/keinn51/Book_Comment_Web/commit/73aba1451fefdee3c37993aa765a9c3ad5016e32)에서의 파일을 기반으로 한 것이기 때문에 버전이 더해갈수록 더욱 많아졌을 것입니다. 추후 업데이트 예정입니다.

<details>

<summary>리팩토링 결과 하나하나 보기</summary>

- Anchor(2개 결과 - 2 파일)
    
    ```jsx
    2개 결과 - 2 파일
    
    src/components/organisms/Footer/index.tsx:
      27              {AnchorArr.map((a) => (
      28:               <Anchor href={a[0]} target="_blank" rel="noreferrer">
      29                  {a[1]}
    
    src/router/DetailPage/index.tsx:
      41                <Image className="default" src={(book as IbookData).coverLargeUrl} alt={(book as IbookData).title} />
      42:               <Anchor className="DetailPageImgDiv" href={(book as IbookData).link} target="_blank" rel="noreferrer">
      43                  More Info?
    ```
    
- Button (6개 결과 - 4 파일)
    
    ```jsx
    6개 결과 - 4 파일
    
    src/components/molecules/ButtonBox/index.tsx:
      15      <div data-mode={className}>
      16:       <Button className={className + 'Left'} onClick={firstOnClick}>
      17          <FontAwesomeIcon icon={faChevronLeft} style={{ color: '#00000030' }} />
      18        </Button>
      19:       <Button className={className + 'Right'} onClick={secondOnClick}>
      20          <FontAwesomeIcon icon={faChevronRight} style={{ color: '#00000030' }} />
    
    src/components/molecules/InputButton/index.tsx:
      37        ></Input>
      38:       <Button className={className}>{ButtonImg(className)}</Button>
      39      </Sform>
    
    src/components/organisms/SliderModal/index.tsx:
      39        <div>
      40:         <Button className="closeBtn" onClick={onClickCloseBtn}>
      41            <Image
    
      45          </Button>
      46:         <Button className="resetBtn" onClick={onClickSort}>
      47            <Image
    
    src/router/Search/index.tsx:
      29              >
      30:               <Button className="Search" onClick={onClickOutBtn}>
      31                  <FontAwesomeIcon icon={faChevronCircleLeft} style={{ fontSize: '25px', color: '#D7DBDD' }} />
    ```
    
- Image(7개 결과 - 5 파일)
    
    ```jsx
    7개 결과 - 5 파일
    
    src/components/molecules/LinkImage/index.tsx:
      27        <Link to={`/comment/${isbn}`}>
      28:         <Image className="SliderImg" src={coverImg} alt={title} />
      29          <ImgWrapper className="SliderImg" shortcomment={shortcomment} rating={rating} />
    
    src/components/molecules/SocialLogin/index.tsx:
      13        <InnerContainer>
      14:         <ImageDiv
      15            className="SocialLogin"
    
      21  
      22:         <ImageDiv
      23            className="SocialLogin"
    
    src/components/organisms/MybooksSlider/index.tsx:
      51                <GuideDiv>
      52:                 <Image
      53                    className="MainSlider"
    
    src/components/organisms/SearchRender/index.tsx:
      29          <ImgDiv data-Left={imgLeft} data-Bottom={imgBottom}>
      30:           <Image className="SearchRender" src={book.coverLargeUrl} alt={book.title} onClick={onClickImg} />
      31          </ImgDiv>
    
    src/components/organisms/SliderModal/index.tsx:
      40          <Button className="closeBtn" onClick={onClickCloseBtn}>
      41:           <Image
      42              className="closeBtn"
    
      46          <Button className="resetBtn" onClick={onClickSort}>
      47:           <Image
      48              className="resetBtn"
    
    src/router/DetailPage/index.tsx:
      33              <Paragraph className="DetailPageTopBtn" onClick={navigate}>
      34:               <Image
      35                  className="DetailPageXBtn"
    
      40              <ImgDiv>
      41:               <Image className="default" src={(book as IbookData).coverLargeUrl} alt={(book as IbookData).title} />
      42                <Anchor className="DetailPageImgDiv" href={(book as IbookData).link} target="_blank" rel="noreferrer">
    ```
    
- Input(6개 결과 - 4 파일)
    
    ```jsx
    6개 결과 - 4 파일
    
    src/components/molecules/InputBox/index.tsx:
      21        <TagDiv data-mode={tagClassName}>{tagText}</TagDiv>
      22:       <Input
      23          className={inputClassName}
    
    src/components/molecules/InputButton/index.tsx:
      28      <Sform onSubmit={onSubmit} data-mode={className}>
      29:       <Input
      30          className={className}
    
    src/components/molecules/SubmitForm/index.tsx:
      20          <BtnContainer data-mode={className}>
      21:           <InputBox inputClassName="SubmitForm" type="submit" value={value} />
      22          </BtnContainer>
    
    src/components/molecules/TextAreas/index.tsx:
      16      <Wrapper>
      17:       <InputBox
      18          tagClassName="AuthInputTag"
    
      26        />
      27:       <InputBox
      28          tagClassName="AuthInputTag"
    
      37        {signUp && (
      38:         <InputBox
      39            tagClassName="AuthInputTag"
    ```
    
- Paragraph(17개 결과 - 9 파일)
    
    ```jsx
    17개 결과 - 9 파일
    
    src/components/molecules/ImgWrapper/index.tsx:
      14      <Wrapper data-mode={className}>
      15:       <Paragraph className="MybookImgComment">{shortcomment}</Paragraph>
      16        <Rating>
      17          <hr />
      18:         <Paragraph className="MyBookImgRating">{rating ? `Rating : ${rating} / 5` : 'Please Eval'}</Paragraph>
      19        </Rating>
    
    src/components/molecules/SubmitForm/index.tsx:
      23        </div>
      24:       <Paragraph className="SubmitForm">{error}</Paragraph>
      25      </Form>
    
    src/components/organisms/DetailComment/index.tsx:
      59        <Description>
      60:         <Paragraph className="default">{(book as IbookData).description}</Paragraph>
      61        </Description>
    
      65      <>
      66:       <Paragraph className="DetailCommentLong">{longComment}</Paragraph>
      67        <SpanBox
    
    src/components/organisms/DetailLetters/index.tsx:
      28      <div>
      29:       <Paragraph className="DetailTitle">{book.title}</Paragraph>
      30        {infoArr.map(
    
    src/components/organisms/Footer/index.tsx:
      21          <div style={{ margin: '15px 0' }}>
      22:           <Paragraph className="Footer">All designs and animations were made by the author himself.</Paragraph>
      23:           <Paragraph className="Footer">So unauthorized distribution is prohibited.</Paragraph>
      24          </div>
    
      34          <div style={{ margin: '15px 0' }}>
      35:           <Paragraph className="Footer">@ 2022 BookComment from Kyungsle</Paragraph>
      36          </div>
    
    src/components/organisms/Header/index.tsx:
      21            {isLoggedIn ? (
      22:             <Paragraph className="HeaderAuth" onClick={onClickLogout}>
      23                Logout
    
      25            ) : (
      26:             <Paragraph className="HeaderAuth" onClick={onClickLogin}>
      27                Login
    
    src/components/organisms/MyInfo/index.tsx:
      23            <TitleBox>
      24:             <Paragraph className="MyInfo TB title">How to use</Paragraph>
      25:             <Paragraph className="MyInfo TB hello">오늘도 Book Comment를 찾아주셔서 감사합니다.</Paragraph>
      26:             <Paragraph className="MyInfo TB guide">
      27                원하시는 책을 검색해 후기를 달아보세요. 내가 읽었던 책들도 보여준답니다. 책을 검색해보세요!
    
    src/components/organisms/SearchRender/index.tsx:
      32          <LetterDiv data-Left={letterLeft} data-Bottom={letterBottom}>
      33:           <Paragraph className="SearchRenderTitle">
      34              {book.title.length < 22 ? book.title : book.title.length >= 22 ? book.title.slice(0, 22) + '...' : null}
      35            </Paragraph>
      36:           <Paragraph className="SearchRenderInfo">
      37              {book.author ? book.author : book.pubDate ? GetDate(book.pubDate) : book.publisher}
    
    src/router/DetailPage/index.tsx:
      32            <Container>
      33:             <Paragraph className="DetailPageTopBtn" onClick={navigate}>
      34                <Image
    ```
    
- Span(29개 결과 - 9 파일)
    
    ```jsx
    29개 결과 - 9 파일
    
    src/components/molecules/SpanBox/index.tsx:
      34      <Wrapper data-mode={className} onClick={divOnClick}>
      35:       <Span className={className + 'First'} onClick={fisrtOnClick}>
      36          {firstChild}
      37        </Span>
      38:       <Span className={className + 'Second'} onClick={secondOnClick} visibility={secondVisible}>
      39          {secondChild}
      40        </Span>
      41:       <Span className={className + 'Third'} onClick={thirdOnClick} visibility={thirdVisible}>
      42          {thirdChild}
    
    src/components/organisms/Auth/index.tsx:
      34                <>
      35:                 <Span className="AuthGuide">이미 계정이 있으신가요?</Span>
      36:                 <Span onClick={() => setSingUp((prev) => !prev)} className="AuthToggle">
      37                    Log in
    
      41                <>
      42:                 <Span className="AuthGuide">회원가입을 원하시나요?</Span>
      43:                 <Span onClick={() => setSingUp((prev) => !prev)} className="AuthToggle">
      44                    Sing up
    
    src/components/organisms/DetailComment/index.tsx:
      47        {LonglineTextArea(longComment, onCangeLongComment)}
      48:       <SpanBox
      49          className="DetailComment"
    
      61        </Description>
      62:       <SpanBox className="DetailComment" firstChild="Comment" fisrtOnClick={onClickInfoBtn} />
      63      </>
    
      66        <Paragraph className="DetailCommentLong">{longComment}</Paragraph>
      67:       <SpanBox
      68          className="DetailComment"
    
    src/components/organisms/DetailLetters/index.tsx:
      31          (elem) =>
      32:           elem[0] && <SpanBox className="DetailPage" firstChild={elem[1]} secondChild={elem[2]} secondVisible={true} />,
      33        )}
      34        {!infoMode && (
      35:         <SpanBox
      36            className="DetailPage"
    
      41                  <TextArea className="DetailPageRating" onChange={onChangeRating} value={rating} />
      42:                 <Span className="DetailPageRtnComment">5점이 만점입니다.</Span>
      43                </>
      44              ) : (
      45:               <Span className="DetailPage">{rating}</Span>
      46              )
    
      51        {!infoMode && (
      52:         <SpanBox
      53            className="DetailPage"
    
      63              ) : (
      64:               <Span className="DetailPage">{shortComment}</Span>
      65              )
    
    src/components/organisms/Loading/index.tsx:
      12        <div className="container">
      13:         <Span className="Loading">Book Comment</Span>
      14          <LoadAnimation>
    
    src/components/organisms/MainSearch/index.tsx:
      10          <div className="search">
      11:           <Span className="MainSearch">Search Book</Span>
      12          </div>
    
    src/components/organisms/MyInfo/index.tsx:
      31              <div>
      32:               <Span className="MyInfo IB title">{'Read'}</Span>
      33              </div>
      34              <div>
      35:               <Span className="MyInfo IB info">{bookCount}개 읽으셨습니다</Span>
      36              </div>
      37              <div>
      38:               <Span className="MyInfo IB title">{`Best Book`}</Span>
      39              </div>
      40              <div>
      41:               <Span className="MyInfo IB info">{bestBook}</Span>
      42              </div>
      43              <div>
      44:               <Span className="MyInfo IB title">{`Best Category`}</Span>
      45              </div>
      46              <div>
      47:               <Span className="MyInfo IB info">{bestCategory}</Span>
      48              </div>
    
    src/components/organisms/SliderTopBox/index.tsx:
      30            <div>
      31:             <Span className="SliderTopTitle">My books</Span>
      32            </div>
    
      34              {ToggleArr.map((name: string) => (
      35:               <Span onClick={onClickToggle} className="SliderTopToggle">
      36                  {name}
    
      45                <div>
      46:                 <Span className="default">{e}</Span>
      47                </div>
    
    src/router/Search/index.tsx:
      23            <Header>
      24:             <SpanBox
      25                className="Search"
    
      40                      <Next data-Left={e / 2 === 0 ? '750px' : '0'}>
      41:                       <SpanBox className="SearchClickDiv" divOnClick={onClickNextBtn} firstChild="next">
      42                          <FontAwesomeIcon icon={faArrowRight} style={{ fontSize: '15px' }} />
    ```
    
- TextArea(3개 결과 - 2 파일)
    
    ```jsx
    3개 결과 - 2 파일
    
    src/components/molecules/SubmitForm/index.tsx:
      11        <div className="inner" data-mode={className}>
      12:         <TextAreas
      13            email={email}
    
    src/components/organisms/DetailLetters/index.tsx:
      40                <>
      41:                 <TextArea className="DetailPageRating" onChange={onChangeRating} value={rating} />
      42                  <Span className="DetailPageRtnComment">5점이 만점입니다.</Span>
    
      56              editMode ? (
      57:               <TextArea
      58                  className="DetailPageOneline"
    ```
    
- ButtonBox(결과 1개 - 1개 파일)
    
    ```jsx
    결과 1개 - 1개 파일
    
    src/components/organisms/MybooksSlider/index.tsx:
      37              <SliderViewer trans={trans} mybooks={mybooks} />
      38:             <ButtonBox className="MainSlider" firstOnClick={onClickL} secondOnClick={onClickR} />
      39            </div>
    ```
    
- ImageDiv(2개 결과 - 1개 파일)
    
    ```jsx
    2개 결과 - 1개 파일
    
    src/components/molecules/SocialLogin/index.tsx:
      13        <InnerContainer>
      14:         <ImageDiv
      15            className="SocialLogin"
    
      21  
      22:         <ImageDiv
      23            className="SocialLogin"
    ```
    
- ImgWrapper(결과 1개 - 1개 파일)
    
    ```jsx
    결과 1개 - 1개 파일
    
    src/components/molecules/LinkImage/index.tsx:
      28          <Image className="SliderImg" src={coverImg} alt={title} />
      29:         <ImgWrapper className="SliderImg" shortcomment={shortcomment} rating={rating} />
      30        </Link>
    ```
    
- InputBox(4개 결과 - 2 파일)
    
    ```jsx
    4개 결과 - 2 파일
    
    src/components/molecules/SubmitForm/index.tsx:
      20          <BtnContainer data-mode={className}>
      21:           <InputBox inputClassName="SubmitForm" type="submit" value={value} />
      22          </BtnContainer>
    
    src/components/molecules/TextAreas/index.tsx:
      16      <Wrapper>
      17:       <InputBox
      18          tagClassName="AuthInputTag"
    
      26        />
      27:       <InputBox
      28          tagClassName="AuthInputTag"
    
      37        {signUp && (
      38:         <InputBox
      39            tagClassName="AuthInputTag"
    ```
    
- InputButton(2개 결과 - 2 파일)
    
    ```jsx
    2개 결과 - 2 파일
    
    src/components/organisms/Header/index.tsx:
      18        <RightSection>
      19:         <InputButton className="Header" />
      20          <div className="auth">
    
    src/components/organisms/MainSearch/index.tsx:
      13          <SearchBar>
      14:           <InputButton className="MainSearch" InputPlaceHolder="Free search book you want!" />
      15          </SearchBar>
    ```
    
- LinkImage(결과 1개 - 1개 파일)
    
    ```jsx
    결과 1개 - 1개 파일
    
    src/components/organisms/SliderViewer/index.tsx:
      17            return (
      18:             <LinkImage
      19                key={book.isbn}
    ```
    
- SocialLogin(10개 결과 - 3 파일)
    
    ```jsx
    결과 1개 - 1개 파일
    
    src/components/organisms/Auth/index.tsx:
      48            </SignUpOrLogin>
      49:           <SocialLogin onSocialClick={onSocialClick} />
      50          </Container>
    ```
    
- SortedDiv(3개 결과 - 1개 파일)
    
    ```jsx
    3개 결과 - 1개 파일
    
    src/components/organisms/SliderModal/index.tsx:
      24            categoryList.map((name: string) => {
      25:             return <SortedDiv className="SliderTopBox" onClick={onClickSort} text={name} id="cg" />;
      26            })}
    
      28            ratingSection.map((elem) => {
      29:             return <SortedDiv className="SliderTopBox" onClick={onClickSort} text={elem} id="rt" />;
      30            })}
    
      35              .map((year) => {
      36:               return <SortedDiv className="SliderTopBox" onClick={onClickSort} text={year} id="yr" />;
      37              })}
    ```
    
- SpanBox(8개 결과 - 3 파일)
    
    ```jsx
    8개 결과 - 3 파일
    
    src/components/organisms/DetailComment/index.tsx:
      47        {LonglineTextArea(longComment, onCangeLongComment)}
      48:       <SpanBox
      49          className="DetailComment"
    
      61        </Description>
      62:       <SpanBox className="DetailComment" firstChild="Comment" fisrtOnClick={onClickInfoBtn} />
      63      </>
    
      66        <Paragraph className="DetailCommentLong">{longComment}</Paragraph>
      67:       <SpanBox
      68          className="DetailComment"
    
    src/components/organisms/DetailLetters/index.tsx:
      31          (elem) =>
      32:           elem[0] && <SpanBox className="DetailPage" firstChild={elem[1]} secondChild={elem[2]} secondVisible={true} />,
      33        )}
      34        {!infoMode && (
      35:         <SpanBox
      36            className="DetailPage"
    
      51        {!infoMode && (
      52:         <SpanBox
      53            className="DetailPage"
    
    src/router/Search/index.tsx:
      23            <Header>
      24:             <SpanBox
      25                className="Search"
    
      40                      <Next data-Left={e / 2 === 0 ? '750px' : '0'}>
      41:                       <SpanBox className="SearchClickDiv" divOnClick={onClickNextBtn} firstChild="next">
      42                          <FontAwesomeIcon icon={faArrowRight} style={{ fontSize: '15px' }} />
    ```
    
- SubmitForm(결과 1개 - 1개 파일)
    
    ```jsx
    결과 1개 - 1개 파일
    
    src/components/organisms/Auth/index.tsx:
      19          <Container onClick={(e) => e.stopPropagation()}>
      20:           <SubmitForm
      21              className="Auth"
    ```
    
- TextAreas(결과 1개 - 1개 파일)
    
    ```jsx
    결과 1개 - 1개 파일
    
    src/components/molecules/SubmitForm/index.tsx:
      1  import React from 'react';
      2: import TextAreas from '@components/molecules/TextAreas';
      3  import { BtnContainer, Form } from './styles';
    ```
    

</details>

<br/>


### [🌟 18개의 컴포넌트가 52개 파일에서 총 104번 재사용되고 있습니다. 🌟]()

## 😂 리팩토링 단점

### 💡 Atomic design은 전체 코드 길이가 무조건 적으로 줄지는 않습니다.

Atomic design을 적용하면서 느낀점은, 이 디자인 패턴을 적용한다고 해서 전체 코드의 길이가 무조건적으로 줄어들지는 않는다는 것입니다. 오히려 큰 프로젝트에서 수 많은 코드를 작성하면서 코드 재사용을 할 기회가 많아야 정말 효율적으로 사용할 수 있을 것 같습니다. 저의 지금 프로젝트는 규모가 작아서 오히려 재사용을 할 컴포넌트들을 따로 빼주는 과정에서 코드의 길이가 많이 늘었습니다. 

앞으로 계속 개발해나갈 프로젝트이기 때문에 미래를 생각한다면 괜찮겠지만 지금 당장은 그 코드 길이가 늘어났으며 이는 react 성능에도 영향을 줄 것이라고 생각합니다.

- 리팩토링 이전

![Untitled](https://user-images.githubusercontent.com/79993356/164014031-d3de60f9-f1e9-497d-8da5-c45374a799ba.png)

리팩토링 전의 코드 상태입니다. 이는 lighthouse라는, 크롬의 extension을 통해 분석을 진행했습니다. 여기서 번들링 파일인 app.js의 크기가 1.8MiB 인 것이 보입니다.

- 리팩토링 이후

![Untitled (1)](https://user-images.githubusercontent.com/79993356/164014042-94de18a3-b916-4e39-b38d-86e4d68384e5.png)

오히려 app.js의 크기가 늘어버렸습니다. 원래는 그 크기가 1.8MiB 였는데 지금 3.1MiB가 되었으니 무려 58%나 증가한 수치입니다. 이는 사용성에도 영향을 줄 것입니다.

### css가 너무 분산되어 있음

css 코드가 너무나도 많이 분산되어 있기 때문에 css를 전체적으로 수정하기 위해서는 여러가지의 css파일을 찾아서 열어야 합니다. 만약 Auth라는 organism를 참고하고 싶다고 해봅니다.

![image](https://user-images.githubusercontent.com/79993356/165013278-216a9753-6188-45f7-9349-452d01ed32b0.png)

이런 식으로 벌써 **여섯개**의 css파일을 열어야 합니다. 게다가 코드를 수정하기에도 어려움이 많습니다. 따라서 css파일을 organism 단위로 모으는 방법으로 진행해야 할 것 같습니다.

## 🧸 atomic design 참고 자료들

[https://ui.toast.com/weekly-pick/ko_20200213](https://ui.toast.com/weekly-pick/ko_20200213)

[https://zoomkoding.github.io/디자인패턴/우아한테크캠프/2020/07/09/atomic-design-pattern.html](https://zoomkoding.github.io/%EB%94%94%EC%9E%90%EC%9D%B8%ED%8C%A8%ED%84%B4/%EC%9A%B0%EC%95%84%ED%95%9C%ED%85%8C%ED%81%AC%EC%BA%A0%ED%94%84/2020/07/09/atomic-design-pattern.html)

[Effective Atomic Design](https://kciter.so/posts/effective-atomic-design)

[아토믹 디자인(Atomic Design) 적용기 : 한계점, 단점](https://sumini.dev/guide/009-dont-use-atomic-design/)

[Stop Using Atomic Design Pattern](https://jbee.io/react/stop-using-atomic-design/)