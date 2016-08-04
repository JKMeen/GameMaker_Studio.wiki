Welcome to the GameMaker_Studio wiki!

게임메이커

□ 스프라이트
  ○ create 또는 step 이벤트
    * sprite_index = 스프라이트 이미지; : 스프라이트의 이미지를 변경
    * image_index = 숫자; : 지정한 스프라이트 내의 이미지 중 선택
      - 0 : 0번째 이미지 선택
      - -1 : 재생된 이미지를 출력
    * image_speed = 숫자(0~1); : 이미지의 스피드를 설정
      - room에서 설정한 room speed 가 30일 경우, 0.1를 선택하면 3 speed가 되는 것.
    * image_blend = 색상(c_color); : 해당 스프라이트에 색상을 입힌다.
      - c_white : 처음의 색상으로 설정한다.(투명한 색)
      - c_yellow, c_blue, c_aqua 등등
    * image.weight : 해당 스프라이트의 넓이를 반환
    * image.height : 해당 스프라이트의 높이를 반환

  ○ draw 이벤트
    * draw_sprite_ext(스프라이트, x좌표, y좌표, 가로사이즈, 세로사이즈, angle, color, alpha); 
      - 해당 좌표에 오브젝트가 아닌 설정한 스프라이트를 그려준다.
    * draw_text(x, y, ‘텍스트’); : 해당 좌표에 텍스트를 draw한다.
    * draw_text_ext(x, y, ‘텍스트’, weight, alpha); : 해당 좌표에 텍스트를 draw한다. // 크기, 투명도 조절 추가
 
□ 사운드
    * audio_stop(사운드); : (사운드)를 중지한다.
      - audio_stop_all(); : 현재 모든 사운드를 중지한다. // 룸 변경 시 사용
    * sound_play(사운드, 순서, 루프(1,0)); : 해당 사운드를 플레이, 중요순서, 루프 (한 번만 플레이할 것 인지 설정)

□ 스크립트
    * 스크립트(); : 해당 스크립트를 불러온다.
    * 스크립트 변수 사용법
      
/// script_a 스크립트
if ( keyboard_check(vk_down) ) {
    y += argument0;
} 
if ( keyboard_check(vk_up) ) {
    y -= argument0;
}
if ( place_free(x, y+3) ) {
    vspeed = argument1;
}
/// 스크립트를 사용할 오브젝트
script_a(3, 15); // 각각 argument 0, 1에 넣어진다.


    * global.변수 : 전역 변수로 설정 // 모든 인스턴스(오브젝트)에 적용 가능
    * 오브젝트.변수 : 해당 오브젝트의 변수를 변경한다. // ex) O_Player.x = 3 : 플레이어의 x값을 3으로 지정
    * exclusive(^) : 전등 스위치와 같은 원리 // ex) 임의의 bool 변수(tf) 일 경우 tf가 0일 때 tf ^= tf을 하면 1이 됨

  ○ 랜덤 함수
    * random_range(0,100); : 0~100 사이의 숫자중 하나를 랜덤으로 선택
    * choose(0,1,2,3,4); : 0, 1, 2, 3, 4 중 하나를 랜덤으로 선택

  ○ 키보드 입력 체크
    * keyboard_check(키보드); : ()안의 키가 눌렀는지 체크.
      - (키보드) 중요키 : vk_space, vk_up, vk_left 등
      - (키보드) 영어키 : ord(‘X’), ord(‘Z’) 등
    * keyboard_check_pressed(키보드); : ()안의 해당 키를 눌렀을 때 체크.
    * keyboard_check_released(키보드); : ()안의 해당 키를 뗐을 때 체크.

  ○ 이동 구현
    * x += 1; or x -= 1; // 좌표 이동
    * y += 1; or y -= 1; // 좌표 이동
    * friction : 마찰력
      
if (place_meeting(x,y,O_Player)) { // 지금 지형이 플레이어와 만나면
    O_Player.vspeed = -5;       // 플레이어의 vspeed를 –5로 변경한다.
}


  ○ 중력 구현
    * gravity
    * vspeed
      - vspeed > 0; : 오브젝트 중력 y++
      - vspeed = 0; : 오브젝트 중력의 값이 0 (정지 상태)
      - vspeed < 0; : 오브젝트 중력 y-- (하늘로 올라감) 
      - 점프 지형 예제 (if문, 충돌, 다른 오브젝트의 변수 불러옴(vspeed))
       
  ○ 오브젝트 충돌 체크
    * place_empty(); : 빈 공간일 경우(룸 밖)
    * place_free(x, y); : 현재 오브젝트의 x, y 좌표가 다른 오브젝트와 충돌하고 있지 않을 경우
    * place_meeting(x, y, 오브젝트); : 현재 오브젝트의 x, y 좌표가 지정한 오브젝트와 충돌할 경우
    * 몇 번째 오브젝트와 충돌했는지 알아보는 법
      
n = instance_number(오브젝트);
for (i = 0; i <= n; i++) { //게임메이커에서는 변수 생성 시 인자 타입을 설정 하지 않는다.
    crash = instance_find(오브젝트, I); 
     // 충돌한 i번째 인스턴스를 임의의 변수 crash에 넣어줌
    switch (crash) {
        case 0 : 스크립트내용; break;
    }
}


  ○ 상대 오브젝트와의 거리 구하기
    * 임의의 변수(distance) = sqrt(sqrt(x-O_Player.x)*sqrt(y-O_Player.y));
       // sqrt 또는 sqr : 제곱근(square root)
      
distance = sqrt(sqrt(x-O_Player.x)*sqrt(y-O_Player.y));
if (distance <=50 && O_player.x>x) {
    image_blend = c_aqua;
} // 현재 오브젝트와 대상 오브젝트와의 거리가 50보다 작을 경우

  ○ 타겟 오브젝트를 바라보는 화살표(8방향)
    * angle : 회전 각도
      
/// 해당 오브젝트를 바라보는 화살표 ( 시작 스프라이트 : → )
tarx = x – target.x; // +/0/- 값을 구함
tary = y – target.y; // 2차원 배열이므로 y가 크면 아래쪽임
if ( tarx > 0 ) {
    if ( tary < 0 ) { // 1시 방향
        angle = 45;
    } else if ( tary == 0 ) { // 3시 방향
        angle = 0;
    } else if ( tary > 0 ) { // 5시 방향
        angle = 315;
    }
} else if ( tarx == 0 ) {
    if ( tary < 0 ) { // 12시 방향
        angle = 90;
    } else if ( tary == 0 ) { // 정중앙 (접함)
        
    } else if ( tary > 0 ) { // 6시 방향
        angle = 270;
    }
} else if ( tarx < 0 ) {
    if ( tary < 0 ) { // 11시 방향
        angle = 135;
    } else if ( tary == 0 ) { // 9시 방향
        angle = 180;
    } else if ( tary > 0 ) { // 7시 방향
        angle = 225;
    }
}


□ 오브젝트
    * instance_create(x, y, 오브젝트); : 해당 좌표에 오브젝트를 생성한다.
    * instance_create_ext(x, y, 오브젝트, weight, height, angle, color, alpha); 
      : 해당 좌표에 오브젝트를 생성한다. // (x좌표, y좌표, 오브젝트, 넓이, 높이, 회전률, 색상, 투명도)
    * 변수 = instance_find(오브젝트, i); : i번 째 오브젝트의 지정번호를 변수에 집어넣음
    * 변수 = instance_number(오브젝트); : 현재 room안의 해당 오브젝트 총 개수를 변수에 집어넣음
      
if ( instance_number(O_Item) == 0 ) {
    instance_create(x, y, O_Item2);
}

    * instance_destroy(); : 현재 인스턴스를 삭제한다.
    * motion_set(180,10); : 해당 오브젝트를 회전 시킨다. (회전각, 회전스피드)

□ 룸
    * room_goto(룸 명); : 해당 룸으로 이동한다.
    * room_goto_next(); : 다음 룸으로 이동한다.
    * room_restart(); : 해당 룸을 재시작 한다.
    * room_height; : 룸의 높이를 리턴
    * room_weight; : 룸의 넓이를 리턴

/// 미는 벽돌
if ( !place_meeting(x+2, y, O_Wall) or !place_meeting(x-2, y, O_Wall) ) {  
// 벽과 충돌 시 멈춰야하기 때문
	if ( place_meeting(x-1, y, O_Player) ) {
		x+=2; // 짝수, 가로 길이 32에 맞추기 위함
	} else if ( place_meeting(x+1, y, O_Player) ) {
		x-=2;
	}
}

if ( place_free(x, y+3) ) { // 중력
	vspeed = 15;
} else {	
	vspeed = 0;
}
/// 랜덤 벽돌
if ( place_meeting( x, y, O_Play_Bullet ) ) {
	instance_create(x, y, choose(O_Wall, O_Wall2, O_Castle_Wall, O_Castle_Wall_item, O_Magma_Wall) )
	instance_destroy();
}

