CSS는 HTML 요소에 스타일(색, 크기, 배치 등)을 입히는 용도
하지만 단순 "색칠" 도구를 넘어서 레이아웃, 애니메이션, 인터랙션까지 담당.

### 기본 구조

```css
선택자 {
  속성: 값;
}
```

- 선택자(Selector): 어떤 HTML 요소를 선택할지 지정

- 속성(Properties): 스타일 종류 (예: color, font-size, display 등)

- 값(Value): 적용할 스타일 값 (예: red, 16px, flex 등)

### style을 html페이지에 적용하는 세가지 방법.

1 inline (HTML태그안에 적용)

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="”utf-8”" />
    <title>World !</title>
  </head>

  <body>
    <span style="”color:red;”"> HELLO World ! </span>
  </body>
</html>
```

#### 장점

- 즉시 적용 가능: 별도 파일 없이 바로 눈에 띄게 적용된다.

- 우선순위가 가장 높음: 다른 CSS 방식보다 강하게 적용된다.

- 간단한 테스트나 특수한 상황에서 편리하다.

#### 단점

- 유지보수 최악: 스타일이 여기저기 섞이면 구조가 엉망이 된다.

- 재사용 불가: 같은 스타일을 여러 요소에 적용하려면 매번 복붙해야 함.

2 internal (style태그로 지정)

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="”utf-8”" />
    <title>World !</title>
    <style>
      span {
        color: red;
      }
    </style>
  </head>

  <body>
    <span> HELLO world ! </span>
  </body>
</html>
```

#### 장점

- HTML 안에서 스타일을 집중 관리 가능: 파일 하나만 보면 전체 스타일을 파악할 수 있다.

- 작은 프로젝트에 적합: 페이지가 1~2개인 소규모 프로젝트라면 적당하다.

#### 단점

- 파일 크기 증가: 스타일이 많아지면 HTML 자체가 커진다.

- 스타일 중복 관리 어려움: 페이지 수가 늘어나면 각 파일마다 스타일을 수정해야 한다.

- 코드 분리 부족: 구조가 복잡해질수록 유지보수가 어려워진다.

3 external (외부 css파일로 만들기)

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="”utf-8”" />
    <title>World !</title>
    <link rel=”stylesheet” type=”text/css” href=”main.css” />
  </head>

  <body>
    <span> HELLO World ! </span>
  </body>
</html>
```

#### 장점

- HTML과 CSS의 완벽한 분리: 유지보수, 협업, 리팩터링이 용이하다.

- 캐싱 가능: 브라우저가 CSS 파일을 캐싱해서 페이지 로딩 속도가 빨라진다.

- 스타일 일관성 유지: 여러 페이지에서 같은 CSS 파일을 공유 가능하다.

- 모듈화/최적화에 유리하다.

#### 단점

- 추가 HTTP 요청이 필요: CSS 파일을 따로 가져오므로 초기 로딩이 살짝 느려질 수 있다.
  (하지만 요즘은 HTTP/2 덕분에 이 단점이 거의 사라짐)

- 초기 개발 속도는 약간 느릴 수 있다: 파일을 나눠야 하니까.

---

### CSS특징 - Cascading

CSS는 다양한 방식으로 여기저기 중복으로 코딩할 수 있다. 그럼에도 브라우저는 어떠한 오류를 일으키지 않는다.

다만 브라우저는 최종적으로 어떤 스타일을 표현할지를 결정한다. 그때 룰을 가지고 있다.

기본적으로 스타일 정보는 ‘경쟁’에 의해서 결정된다.

동일하면 나중에 선언한 것이 적용됨

```css
span {
  color: red;
}

span {
  color: blue;
}
//blue가 적용됨

구체적인 것이 있다면 먼저 적용됨 (specificity) body > span {
  color: red;
}

span {
  color: blue;
}
//red 가 더 구체적인 selector임으로 red가 적용됨.
하나의 엘리먼트에 아이디,
클래스가 존재한다면 아이디가 최우선 적용됨. #a {
  color: red;
}

.b {
  color: blue;
}

div {
  color: green;
}
//id > class > element 순으로 우선 적용됨. 따라서 red가 적용됨.
```

3. CSS특징. 상속
   css 속성은 하위 태그에 상속된다.
   box관련 스타일은 제외 (border, padding, margin)

```css
body {
  color: red;
}
```

라고 했을때 body 태그 안에 엘리먼트는 모두 상속되어 red색깔을 가진다.

```html
<body>
  <div id="jisu">
    <div>
      <span> span tag </span>
      <!--red-->
    </div>
    <span> span tag 2 </span>
    <!--red-->
  </div>
  <body></body>
</body>
```

### CSS Selector

CSS Selector는 복잡한 DOM Tree를 찾기 위한 문법이다.

다시말해, tag, id, class, html 태그속성을 활용해 원하는 node를 쉽게 찾아주는 방법이다.

selector는 꽤 복잡한 규칙을 가지고 있음으로 그때그때 찾아서 적용하며, 차츰 외우도록 한다.

4.1 HTML Tag로 지정하기.
아래에서 span태그로 span태그를 찾았다.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="”utf-8”" />
    <title>World !</title>
    <style>
      span {
        color: red;
      }
    </style>
  </head>

  <body>
    <span> HELLO World ! </span>
  </body>
</html>
```

4.2 ID로지정하기.
ID가 span tag인 span 엘리먼트를 지정했다.
ID는 문서에서 재사용하지 않고, 하나만 존재하는 것이 좋다.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="”utf-8”" />
    <title>World !</title>
    <style>
      #spantag {
        color: red;
      }
    </style>
  </head>

  <body>
    <span id="”spantag”"> HELLO World ! </span>
  </body>
</html>
```

4.3 CLASS 로 지정하기.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="”utf-8”" />
    <title>World !</title>
    <style>
      .spanClass {
        color: red;
      }
    </style>
  </head>
  <body>
    <span class="spanClass"> HELLO World ! </span>
  </body>
</html>
```

4.4 CSS Selector 다양한 활용
id,class 요소 선택자와 함께 활용

```css
#myid {color : red}
div.myclassname { color : red}
그룹선택

h1, span, div { color :red }
h1, span, div#id {color : red}
h1.span, div.classname { color : red}
하위요소 선택
```

```html
<div id="”jisu”">
  <div>
    <span> span tag </span>
  </div>
  <span> span tag 2 </span>
</div>
```

이렇게 하면 span tag와 span tag2가 모두 선택된다.

```css
#jisu span {
  color: red;
}
```

n번째 자식요소를 선택 (nth-child)

```html
<div id="”jisu”">
  <h2>단락 선택</h2>
  <p>첫번째 단락입니다</p>
  <p>두번째 단락입니다</p>
  <p>세번째 단락입니다</p>
  <p>네번째 단락입니다</p>
</div>
```

이렇게 선언하면 어떤 p태그에 red 가 적용될까?
nth-of-type 라는 셀렉터도 찾아서 nth-child와의 차이를 비교해보자.

```css
#jisu > p:nth-child(2) {
  color: red;
}
```

이것말고도 다양한 CSS Selector 가 존재한다.

---

### css 애니메이션

- Transition

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Transition Example</title>
    <style>
      .button {
        background-color: blue;
        color: white;
        padding: 10px 20px;
        transition: background-color 0.5s ease;
        cursor: pointer;
      }
      .button:hover {
        background-color: red;
      }
    </style>
  </head>
  <body>
    <button class="button">Hover Me</button>
  </body>
</html>
```

transition은 상태 변화(hov﻿er, focus) 가 있을 때만 작동

시작 → 끝 변화만 가능, 중간 애니메이션 없음

- keyframes + animation 등장

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Keyframes Example</title>
    <style>
      @keyframes slide {
        0% {
          transform: translateX(0);
        }
        50% {
          transform: translateX(-200px);
        }
        100% {
          transform: translateX(200px);
        }
      }
      .box {
        width: 50px;
        height: 50px;
        background: green;
        animation: slide 2s infinite alternate;
      }
    </style>
  </head>
  <body>
    <div class="box"></div>
  </body>
</html>
```

@keyframes로 중간 상태 정의 가능

페이지 로드 직후 자동 실행

alternate로 왔다 갔다 왕복

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Transform + Animation Example</title>
    <style>
      @keyframes rotate {
        0% {
          transform: rotate(0deg);
        }
        100% {
          transform: rotate(360deg);
        }
      }
      .spinner {
        width: 50px;
        height: 50px;
        border: 5px solid lightgray;
        border-top: 5px solid blue;
        border-radius: 50%;
        /* animation: rotate 1s linear infinite; */
      }
    </style>
  </head>
  <body>
    <div class="spinner"></div>
  </body>
</html>
```

#### web animation api

CSS 없이 자바스크립트 코드만으로 애니메이션을 만드는 API야.

과거에는 element.style.transform을 매번 수동으로 바꿔야 했는데,

이제는 element.animate()를 쓰면 CSS Keyframes처럼 간단하게 애니메이션을 조작할 수 있어.

✅ CSS Keyframes의 유연성 + JS의 제어력을 둘 다 가져가는 느낌!

```js
element.animate(keyframes, options);
```

keyframes: 어떤 스타일 변화가 일어날지 배열로 전달

options: duration, easing, iterations(반복) 같은 설정

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Web Animations API Example</title>
    <style>
      .box {
        width: 100px;
        height: 100px;
        background: skyblue;
        margin-top: 100px;
      }
    </style>
  </head>
  <body>
    <div class="box" id="box"></div>

    <script>
      const box = document.getElementById("box");

      box.animate(
        [
          { transform: "translateX(0px)", background: "skyblue" },
          { transform: "translateX(300px)", background: "pink" },
        ],
        {
          duration: 2000, // 2초
          iterations: Infinity, // 무한 반복
          direction: "alternate", // 왕복
          easing: "ease-in-out",
        }
      );
    </script>
  </body>
</html>
```

생성된 애니메이션은 Animation 객체를 리턴한다.
그래서 멈추고, 다시 시작하고, 속도를 바꾸는 것도 쉽게 할 수 있어!

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Web Animations API Control Example</title>
    <style>
      .box {
        width: 100px;
        height: 100px;
        background: coral;
        margin-top: 100px;
      }
    </style>
  </head>
  <body>
    <div class="box" id="box"></div>
    <p class="message"></p>

    <script>
      const box = document.getElementById("box");
      const message = document.querySelector(".message");

      const animation = box.animate(
        [{ transform: "translateX(0px)" }, { transform: "translateX(300px)" }],
        {
          duration: 2000, // 2초 동안 이동
          iterations: Infinity, // 무한 반복
        }
      );

      // 3초 후 애니메이션 멈추기
      setTimeout(() => {
        animation.pause();
        message.innerText = "Animation Paused at 3s";
      }, 3000);

      // 5초 후 애니메이션 다시 재생
      setTimeout(() => {
        animation.play();
        message.innerText = "Animation Resumed at 5s";
      }, 5000);

      // 7초 후 재생 속도 2배로 변경
      setTimeout(() => {
        animation.playbackRate = 2;
        message.innerText = "Playback Rate x2 at 7s";
      }, 7000);
    </script>
  </body>
</html>
```

애니메이션 끝나는시점, 시작하는 시점에 다양한 동작을 조절하는것도 가능하다.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Web Animation API</title>
    <style>
      .box {
        width: 100px;
        height: 100px;
        background: dodgerblue;
      }
    </style>
  </head>
  <body>
    <div class="box"></div>

    <script>
      const box = document.querySelector(".box");

      const animation = box.animate(
        // keyframes
        [
          { transform: "translateX(0)", opacity: 0 },
          { transform: "translateX(-50px)", opacity: 1, offset: 0.6 },
          { transform: "translateX(200px)", opacity: 0.5 },
        ],
        // options
        {
          duration: 1000,
          easing: "linear",
          fill: "forwards",
          // iterations: Infinity,
          // direction: 'alternate'
        }
      );

      console.log(animation.finished);

      animation.finished.then((data) => {
        console.log("애니메이션 종료!");
        console.log(data === animation);
      });

      animation.ready.then((data) => {
        console.log("애니메이션 시작!");
        console.log(data === animation);
      });
    </script>
  </body>
</html>
```

#### 예제

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>각각의 객체에 애니메이션 적용하기</title>
    <style>
      .bar-container {
        display: flex;
        align-items: flex-end;
      }
      .bar {
        width: 10px;
        height: 200px;
        margin: 0 10px;
        background-color: lightgray;
        transform-origin: bottom;
      }
      .bar:nth-child(5n + 1) {
        background-color: crimson;
      }
      .bar:nth-child(5n + 2) {
        background-color: gold;
      }
      .bar:nth-child(5n + 3) {
        background-color: forestgreen;
      }
      .bar:nth-child(5n + 4) {
        background-color: dodgerblue;
      }
      .bar:nth-child(5n + 5) {
        background-color: darkorchid;
      }
    </style>
  </head>
  <body>
    <div class="bar-container"></div>

    <script>
      const barContainer = document.querySelector(".bar-container");
      const bars = [];
      let bar;
      for (let i = 0; i < 30; i++) {
        bar = document.createElement("div");
        bar.classList.add("bar");
        barContainer.append(bar);
        bars.push(bar);
      }

      const keyframes = [
        { transform: "scaleY(0)" },
        { transform: "scaleY(1)" },
      ];

      const options = {
        duration: 3000,
        iterations: Infinity,
        direction: "alternate",
        fill: "both",
        easing: "ease-in-out",
      };

      bars.forEach((bar, index) => {
        bar.animate(keyframes, { ...options, delay: index * 200 });
      });
    </script>
  </body>
</html>
```
