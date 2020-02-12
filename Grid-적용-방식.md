# Grid 란? 😳
[참고 링크](https://eblee-repo.tistory.com/48?category=742647) - 저도 이 링크 보고 약간의 수정만 넣어서 그리드를 짰으니 이거 보시면 이해에 무리가 없으실 겁니다!👍

쉽게 생각하면 프론트에서 레이아웃을 짤 때, 전체 가로를 12개의 열로 나눠서 레이아웃을 잡는 방법입니다. (반드시 12개일 필요는 없으나 일반적으로는)

그리드 시스템을 사용하면 각각의 부분이 제멋대로의 가로폭을 가지는 것이 아니라 1칸/2칸/6칸 등의 일정한 넓이를 가지게 되어 통일성이 있고,
레이아웃 잡기에도 편리하다는 장점이 있습니다.

많은 프론트엔드 라이브러리들이 ([bootstrap](https://getbootstrap.com/docs/4.0/layout/grid/), [material UI](https://material-ui.com/components/grid/)) 각자의 grid system을 지원합니다. 라이브러리의 grid system 설명 문서를 읽어보시면 일반적으로 grid system이 어떻게 동작하는지 파악하실 수 있습니다.

프론트엔드 라이브러리의 grid system을 가져가다 쓰면 분명 편리하나, 커스터마이징이 힘들고 사용법을 익혀야 한다는 불편함이 있습니다. 우리는 복잡한 레이아웃이 필요하지 않고, 또 스스로 코딩해보는 것에 의의가 있으므로 그리드를 직접 만들어서 씁니다! (제가 간단따리한 그리드를 만들어 두었습니다!)

# 우리 Grid 사용법 🤔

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
`Column` : 하나의 열을 의미합니다. 해당 열에 들어갈 코드 전체를 감쌉니다.

## 예시로 우리드의 사용법을 알아봅시다
### 1. 우리드 불러오기
```js
// 상대경로임에 주의! component/grid/styles를 불러오시면 됩니다
import { Grid, Row, Col } from '../../components/grid/styles';
```
### 2. 우리드 적용하기
```js
import { Grid, Row, Col } from '../../components/grid/styles';
const ComponentName: React.FC = () => {
return (
        <Grid>
          <Row>
            <Col span={3}>
                12칸 중 3칸을 차지하는 Column
            </Col>
          </Row>
          <Row>
            <Col span={6}>
                12칸 중 6칸을 차지하는 Column
            </Col>
            <Col span={6}>
                12칸 중 6칸을 차지하는 Column
            </Col>
          </Row>
      )
}
```