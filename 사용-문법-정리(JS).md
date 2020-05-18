### 1. 함수형 컴포넌트

 : 라이프사이클 API 도 사용하지 않고, state 도 사용하지 않고, 그냥 props 만 전달해주면 뷰를 렌더링만 해주는 역할이라면 <b>함수형 컴포넌트</b> 형식으로 컴포넌트를 정의 가능.

  - 기본 방식

        function Hello(props) {
            return (
                // Something
                // <div>Hello {props.name}</div>
            );
        }
  - ES6의 화살표 함수

        const Hello = (props) => {
            return (
                // Something
                // <div>Hello {props.name}</div>
            );
        }

  - 비 구조화 할당(= 구조 분해 할당)

        const Hello = ({name}) => {
            return (
                // Something
                // <div>Hello name</div>
            );
        }
     (함수형 컴포넌트를 사용 할 때 첫 마운팅 속도에 있어서는 7% ~ 11% 빠릅니다.)

### 2. 구조 분해 할당

 : <b>구조 분해 할당</b> 구문은 배열이나 객체의 속성을 해체하여 그 값을 개별 변수에 담을 수 있게 하는 JavaScript 표현식

    let a, b, rest;
    [a, b] = [10, 20];

    console.log(a);
    // expected output: 10

    console.log(b);
    // expected output: 20

    [a, b, ...rest] = [10, 20, 30, 40, 50];

    console.log(rest);
    // expected output: Array [30,40,50]