# 해결 한 에러들

- 월드 진입한 사용자 로그 (O)
- 월드 진입 시 초기 데이터 이미지 로딩 (O)
- 빌딩 진입 후 나가는 로직 구현하기 (O)

# 해결 해야 하는 에러들

## 기능

성호

- 캐릭터 모션(O)
- 빌딩, 캐릭터 충돌처리 (X)
- 부드러운 이동 (X) → 안해도 됨
- 로딩 페이지
    
    ⇒ 에러, 로딩페이지 모두 제작, 적용해둠
    
- 로그 → 설정 페이지 갔다 오면 안됨(O)
    
    ⇒ 일단 이부분은 로컬에서 테스트시 확인 불가.. update하게되면 apollo error뜸(graphql Mutation 제거하면 정상작동함..)
    

exec(
`PORT=${maxPort} docker-compose -f ../worker-server/docker-compose.yml -p ${args.name.replace(/\\s/g, '')} up -d`,
);

준혁
- offscreencanvas와 web worker 로직 최종 프로젝트 미적용
- 월드 진입 후 채팅누적(O)
- 채팅 보내는 타겟 설정(O)
- 초기 월드 입장 시 건물 안그려짐 (O)
    
    ⇒ 모든 건물이 백그라운드에 그려진 후에 화면에 디스플레이
    
    ⇒ 만약 또 이슈생기면 그때는 건물 하나그려질때마다 계속 화면에 디스플레이 하는식으로 하기
    
- 채팅 칠때 한글자 버퍼남아서 추가적으로 전송되는것?...(O) ⇒ keyPress로 변경
    
    [한글 입력시 이벤트가 두번 발생됩니다. - 인프런 | 질문 & 답변](https://www.inflearn.com/questions/9010)
    
    [JavaScript Events Handlers - Keyboard and Load Events](https://levelup.gitconnected.com/javascript-events-handlers-keyboard-and-load-events-1b3e46a6b0c3)
    
- 캔버스 창 줄였다가 키면 화면이 비는부분 고려하기 (▲) ⇒ 현재는 윈도우 창 변경후 유저가 한번 움직이면 반영되서 그려지는 형태 ⇒ 아마 바뀔때마다 배경도 그려주도록 시도해보면 좋을듯
    
    ⇒ 지금도 괜찮아보이는데 줌인, 아웃시에만 이상하게됨 ⇒ 이정도는 괜찮아보임
    
- Apollo client cache(O)
    
    [class ApolloClient](https://www.apollographql.com/docs/react/api/core/ApolloClient/)
    
    [[정리] Apollo client 캐시(cache)사용](https://crmrelease.tistory.com/140)
    
    ⇒ update 된 부분만 캐싱된 데이터에 추가하는 방식으로 처리된다.
    

민석

- 빌딩 진입시 건물 짓는 모달에 대한 버튼없애기 (O)
- 나가기 버튼 활성화 (O)
- 건물 내부, 외부 분리 (O)
- 건물 충돌처리 시 세로기준 한줄 아래로 내려가서 적용됨 (▲)
- 월드 동적 생성 할 때 내부 map 동적으로 할당해 줘야함(O) → 빌드 시 월드 두개만 빌드해서 생긴 문제
- 건물 빌드 가능 구역 로직 재구현 (O) → 경우 봐서 마우스이벤트에 유저 달아줘도 됨
- 1번 건물 처리 (O)
- 사용자 탈출 시 카메라 꺼주기 기능 구현 (O) → 근데 잘 모르겠음
- 유저가 동시에 같은 위치에 빌딩 짓는 경우 로직 생각하기 (X)

**공통**

"완료"

- 컴포넌트 메모제이션 (O)
- 처음 진입 시 유저 isinbuilding 설정 해 줘야함(O)
- favicon(O)
- 렌더링 컴포넌트 분리(▲)
- 매직넘버, 주석 제거(O)
- any 스크립트 없애기(O)
- console 지우기 (O)
- 빌딩 컴포넌트도 네이밍변경(O)
- 룸네임 스트링으로 변환하는거 클라 또는 서버중 하나 선택해서 일관하게하기 (O)
- setting에 깨진 사진 교체하기[O]
- 모달 창 공통적으로 디자인 좀 바꾸자 (색상 조합이라도) [O]
- 모달 창 공통적으로 디자인 좀 바꾸자 (색상 조합이라도)