## Grid 란? 😳
[참고 링크](https://eblee-repo.tistory.com/48?category=742647) - 저도 이 링크 보고 약간의 수정만 넣어서 그리드를 짰으니 이거 보시면 이해에 무리가 없으실 겁니다!👍

쉽게 생각하면 프론트에서 레이아웃을 짤 때, 전체 가로를 12개의 열로 나눠서 레이아웃을 잡는 방법입니다. (반드시 12개일 필요는 없으나 일반적으로는)

그리드 시스템을 사용하면 각각의 부분이 제멋대로의 가로폭을 가지는 것이 아니라 1칸/2칸/6칸 등의 일정한 넓이를 가지게 되어 통일성이 있고,
레이아웃 잡기에도 편리하다는 장점이 있습니다.

많은 프론트엔드 라이브러리들이 ([bootstrap](https://getbootstrap.com/docs/4.0/layout/grid/), [material UI](https://material-ui.com/components/grid/)) 각자의 grid system을 지원합니다. 라이브러리의 grid system 설명 문서를 읽어보시면 일반적으로 grid system이 어떻게 동작하는지 파악하실 수 있습니다.

프론트엔드 라이브러리의 grid system을 가져가다 쓰면 분명 편리하나, 커스터마이징이 힘들고 사용법을 익혀야 한다는 불편함이 있습니다. 우리는 복잡한 레이아웃이 필요하지 않고, 또 스스로 코딩해보는 것에 의의가 있으므로 그리드를 직접 만들어서 씁니다! (제가 간단따리한 그리드를 만들어 두었습니다!)

## 우리 Grid 사용법 🤔

우리의 Grid 코드는 components/grid 에서 확인하실 수 있습니다. 44줄밖에 안됩니다.
```js
import styled from 'styled-components';

interface ColPropsType {
  span?: number;
  offset?: number;
}

interface RowPropsType {
  height?: string;
}

export const Grid = styled.div`
  width: 100%;
`;

export const Row = styled.div`
  &::after {
    content: '';
    clear: both;
    display: table;
  }
  ${(props: RowPropsType) => (props.height ? `height:${props.height};` : null)}
  display: flex;
  align-items: center;
`;

const getWidthString = (span: number) => {
  const width = (span / 12) * 100;
  return `width: ${width}%;`;
};

const getOffsetString = (offset: number) => {
  const margin = (offset / 12) * 100;
  return `margin-left: ${margin}%;`;
};

export const Col = styled.div`
  float: left;
  ${(props: ColPropsType) =>
    props.span ? getWidthString(props.span) : 'width:100%;'};
  ${(props: ColPropsType) =>
    props.offset ? getOffsetString(props.offset) : null};
  padding: 0 1rem;
`;

```
우리 그리드의 (이하 우리드) 구성 요소는 Grid, Row, Column 입니다.

`Grid` : Grid 태그로 그리드를 적용할 부분의 코드 전체를 감쌉니다.

`Row` : 그리드의 한 행은 총 12열으로 구성됩니다. Row 태그로 이 한 행의 범위에 해당하는 코드 전체를 감쌉니다.

`Column` : 하나의 열을 의미합니다. 해당 열에 들어갈 코드 전체를 감싸며, 열이 차지할 칸 갯수는 **span** prop으로 넘겨줍니다.

## 예시로 우리드의 사용법을 알아봅시다
### 1. 우리드 불러오기
```js
// 상대경로임에 주의! component/grid/styles를 불러오시면 됩니다
import { Grid, Row, Col } from '../../components/grid/styles';
```
### 2. 우리드 적용하기
제가 만약 게시판을 구성하는데, 전체 가로넓이를 12칸으로 보았을 때 [게시판 목록]에는 3칸을, [게시글 리스트]에는 9칸을 주는 레이아웃을 짜고 싶다고 가정해봅시다!

그렇다면 아래와 같이 우리드를 적용하실 수 있습니다.

```js
import { Grid, Row, Col } from '../../components/grid/styles';
const ComponentName: React.FC = () => {
return (
        <Grid>
          <Row>
            <Col span={3}>
                바로 이곳에 게시판 목록에 해당하는 코드를 넣어주시면 됩니다
            </Col>
            <Col span={9}>
                바로 이곳에 게시판 목록에 해당하는 코드를 넣어주시면 됩니다
            </Col>
          </Row>
      )
}
```

게시판 아래에 각각 3칸씩 차지하는 이미지도 넣고 싶다! 라고 하시면 아래와 같이 추가할 수 있겠죠
```js
import { Grid, Row, Col } from '../../components/grid/styles';
const ComponentName: React.FC = () => {
return (
        <Grid>
          <Row>
            <Col span={3}>
                바로 이곳에 게시판 목록에 해당하는 코드를 넣어주시면 됩니다
            </Col>
            <Col span={9}>
                바로 이곳에 게시판 목록에 해당하는 코드를 넣어주시면 됩니다
            </Col>
          </Row>
          <Row>
            <Col span={3}>
                사진1코드
            </Col>
            <Col span={3}>
                사진2코드
            </Col>
            <Col span={3}>
                사진3코드
            </Col>
            <Col span={3}>
                사진4코드
            </Col>
          </Row>
      )
}
```
새로운 Row 태그를 추가한 것이 보이시나요?

이처럼, Row 는 12행의 새로운 시작을 의미합니다. 이전 Row에서 12칸을 다 채우지 않았어도 (좌측 3칸만 채우고, 9칸은 공백으로 두는 둥) 새롭게 Row 태그를 선언하면 자동으로 줄바꿈이 되며 새로운 12행을 시작합니다.


## 우리드 심화 ✨
레이아웃을 잡을 때 꼭 12칸을 꽉 채우고 싶지 않을 수도 있겠죠?

그냥 중간에 6칸만 사용하고, 좌우로 3칸씩 비우고 싶을 수도 있잖아요? (3/6/3) 이런 식으로, 마치 6칸짜리를 가로로 가운데 정렬한 것처럼 말이죠!

그럴때 사용할 수 있는 기능이 Column의 offset 기능입니다.

Column은 기본적으로 **Grid 태그의 부모의 width를 기준으로 12칸을 나눠, span props로 전달받은 숫자 만큼의 칸을 좌측부터 차곡차곡 차지**하게 되는데요! (이게 핵심입니다)

**offset**을 이용하시면 offset에 정의한 숫자만큼 해당 Column이 margin-left를 가지도록 할 수 있습니다. 만약 우리가 앞서 말한 것처럼 3/6/3 레이아웃을 잡고 싶으면 6짜리 Col에 3만큼의 offset을 주면 되겠죠? 좌측부터 차곡차곡 쌓이니까 우측 3칸의 공백은 따로 신경쓰지 않으셔도 된답니다!

코드는 아래와 같습니다.
```js
import { Grid, Row, Col } from '../../components/grid/styles';
const ComponentName: React.FC = () => {
return (
        <Grid>
          <Row>
            <Col span={6} offset={3}>
                얘는 좌측에서 3만큼 띄워진 6칸짜리 열이 됩니다
            </Col>
          </Row>
          <Row>
            <Col span={3}>
                새로운 Row가 시작되었으니 위에서 줄바꿈이 된 채로 새롭게 3칸짜리 열이 시작됩니다
            </Col>
          </Row>
      )
}
```

span과, offset만 알고 계시다면 grid를 적용하는데에 무리가 없으실 거에요!
직접 한번 레이아웃을 작성해보시길 바랍니다 :)

## 주의점 ⚠️
### Grid의 부모태그에 Width를 설정해주세요!
Grid 코드를 보시면 아시겠지만, Grid는 부모의 width 100% 만큼의 가로길이를 갖습니다. 이 가로길이를 바탕으로 12칸을 나눠가지기 때문에 반드시 Grid의 부모 태그에 width가 설정되어있어야 해요!
```js
export const Grid = styled.div`
  width: 100%;
`;
```

...추가예정...