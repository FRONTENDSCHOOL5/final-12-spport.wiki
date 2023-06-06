## 스타일 컨벤션
### Prettier
`.prettierrc`
```
{
    "printWidth": 80,
    "singleQuote": true,
    "jsxSingleQuote": true,
    "tabWidth": 2,
    "semi": true,
    "trailingComma": "all",
    "bracketSpacing": true,
    "arrowParens": "always"
}
```
| 속성 | 값 | 설명 |
|------|---|---|
| printWidth |80 | 선호되는 한 줄의 길이 |
| singleQuote | true | 쌍따옴표가 아닌 홑따옴표를 사용 |
| jsxSingleQuote | true | JSX에서 홑따옴표를 사용 |
| tabWidth | 2 | 탭을 할 경우 2 스페이스 |
| semi | true | statement 마지막에 세미콜론을 찍음 |
| trailingComma | 'all' | 여러줄로 나뉘었을 때는 쉼표를 사용 |
| bracketSpacing | true | 중괄호 양옆에 한 칸 공백을 추가 |
| arrowParens | 'always' | 화살표 함수에서 괄호 사용 의무화 |
| useTabs | false | 탭을 사용하지 않고 스페이스를 사용 |

### ESlint
ESLint는 자바스크립트에서 문법적 에러를 표시해주는 도구입니다. 저희 팀은 배워가는 과정이기에 에어비앤비보다 조금 더 간편하게 구성되어 있는 네이버 스타일 가이드를 따르겠습니다.

프로젝트의 .eslintrc 는 아래와 같이 통일합니다.
```

{
	"extends": ["react-app", "react-app/jest", "naver" "prettier"],
	"rules": {
		"no-console": 1,
        	"react-hooks/exhaustive-deps": 0,
        	"no-unused-expression": false
	}
}
```
extends 부분에는 확장 설정을 넣어줍니다. naver사의 코딩 스타일을 따르며 prettier을 반영하도록 설정했습니다.
rules에는 extends와 plugins에 대한 세부 설정을 변경하는 코드를 넣을 수 있습니다.. 값을 0으로 주면 에러 검출을 하지 않고, 1로 주면 경고, 2로 주면 에러를 표시합니다.

## Coding 컨벤션 
### HTML/CSS
* 전반적인 HTML/CSS 컨벤션은 TOAST UI의 <a href="https://ui.toast.com/fe-guide/ko_HTMLCSS">FE-GUIDE</a>를 참조합니다. 
* HTML/CSS 클래스 이름
  *클래스 이름은 `요소이름-기능` 이며 요소는 줄일 수 있다면 줄임말을 사용하고 기능은 최대한 한 단어로 사용합니다: `btn-submit`, `inp-email`, `label-email`
  * 기능이 한 단어로 나오지 않을 경우 camel case를 사용합니다: list-currentCart 
  * li는 클래스 이름대신 ul 클래스 선택자의 자식 선택자를 사용합니다: list-currentCart > li
  * 요소가 액티브됐을 경우 클래스에 active를 사용합니다  

### JavaScript
* 전반적인 JavaScript 컨벤션은 Airbnb의 <a href="https://github.com/ParkSB/javascript-style-guide">JS-Guide</a>를 참조합니다. 
* 기명 함수식 대신 화살표 함수 사용를 사용합니다. 
```
const func = () => {
  ...
}
```

* 문자열에 변수를 사용할 때 템플릿 리터럴 문법을 사용합니다
```
const keyString = `this is key ${k}`
```

* 변수명은 camel case에 `요소이름 + 기능`을 사용합니다. 
```
const btnSubmit = document.querySelector('.btn-submit');
```

* 타입 변환할때 parseInt()와 toString()을 사용합니다. 

* 이벤트 핸들러 네이밍 
  * <a href="https://blog.sonim1.com/220">해당 페이지를 참조</a>
  * 접두사 + 기능 + 이벤트
  * 접두사
    * prop에 실제 이벤트가 연결되어 있는 경우 on 접두사를 사용합니다. 
    * 이벤트가 발생했을 때 호출되는 실제 function의 경우 handle 접두사를 사용합니다. 
```
<button className="btn-submit" onClick={props.onSubmitClick}/>
<button className="btn-submit" onClick={this.handleSubmitClick}/>
```




