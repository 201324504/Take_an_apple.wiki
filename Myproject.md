- Roadmap<BR>
▪ 개발 계획<BR>
2017/5/1 ~ 6/23 게임 구현<BR>
2017/7/1 ~ 게임 발전(이하 내용) 구현<BR>
<BR>
- 버전 별 진행 상황<BR>
ver.1.0 Win 함수 구현<BR>
ver.1.1 Win 함수 업그레이드<BR>
ver.2.0 게임 구현(현재 ver.)<BR>
ver.2.1 Start menu 생성 및 게임 난이도 조절<BR>
ver.3.0 GUI 구현<BR>
ver.3.1 소켓 프로그래밍을 이용한 멀티 플레이 지원<BR>
<BR>
- 프로젝트 설명<BR>
▪ 자료구조    <BR>
    진리값 return과 for문의 반복조건을 사용한 복잡한 알고리즘만 있으면 구현되는 프로그램이기 때문에 자료구조가 필요하지 않음.<BR>
▪ 프로젝트 구조<BR>
    makefile<BR>
    Takeanapple(실행 파일)<BR>
    Takeanapple.c<BR>
    Win_base(Win 함수 알고리즘 구현 파일)<BR>
    Win(Win 함수 알고리즘 발전 C파일)<BR>
<BR>
▪ 알고리즘<BR>
    승부를 결정짓는 함수는 이전 단계의 계산(함수)에 영향을 받으므로 Recursion Function의 형태를 사용<BR>
    알고리즘 구현 형태를 Win_base로 구현하고, Win으로 발전시킴<BR>
<BR>
▪ 기본기능<BR>
    Function win : 승부 결과를 계산하는 알고리즘을 이용하여 승부 결과를 진리값으로 return<BR>
    Function best_choice : 컴퓨터가 최선의 방법을 찾는 함수, 최선의 방법이 없을 시 0 return<BR>
    Function computer_choice : 컴퓨터가 자신이 이길 수 있는 방법을 찾는 함수, Best_choice, computer choice로 구현<BR>
    Function human_choice : 사용자가 입력한 개수만큼 사과를 제거하는 값 return<BR>
    Function get_num : 게임이 시작하기 전 사과의 개수를 입력<BR>
    Function get_turn : 입력하는 turn이 0이면 사람, 1이면 computer가 게임을 먼저 시작<BR>
<BR>
▪ 추가기능<BR>
    Function random_choice : 처음 턴에 제한할 사과의 개수를 random 함수로 구현<BR>
    Function x : 현재 선택하지 못하는 사과의 개수 return<BR>
    Function is_over : 가져갈 사과의 개수를 제한하는 함수<BR>
<BR>