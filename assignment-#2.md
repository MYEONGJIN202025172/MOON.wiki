1. 한국 내의 shape 파일 다운
 임의의 shape 파일을 다운을 위해 국가공간정보포털 오픈마켓을 클릭합니다.
 그 중 행정구역시군구_경계 대구 자료를 받았습니다.

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/cd4f3193-3df6-4931-94ef-c66931c73128)

레이어 - 레이어 추가 - 벡터 레이어 추가를 눌러 다운 받은 shp 형식 파일을 열고 레이어 좌표계 설정창을 열어 사용자 정의 좌표 korea 2000 / unified CS 설정합니다. 결과는 다음과 같습니다.

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/8e9a10be-90ab-479b-b689-a3a8ac0c6943)


속성 테이블 확인 결과 폰트가 깨짐. 
레이어에서 우클릭 후 속성창 확인 - 데이터 인코딩 란에서 UTF-8을 EUC-KR로 변경 - 이후 속성 테이블 값을 정상적으로 확인 가능

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/f3bb7140-ec0d-48a1-b9e9-7b2429b16402)

결과

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/63e4351a-c47f-4672-bbc4-d8153fe645d8)



2. csv 파일 또는 엑셀 파일 다운

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/866ae443-76a9-42b6-a2c5-91090152dfd3)


공공데이터포털에서 대구 청소년 보호 기관 현황 다운 후 속성 테이블 확인

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/f1b8fcc8-bc55-4502-a94d-658b8cf7d4b3)

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/17fbd401-390f-4b38-90cf-b71105a602f5)

SGG_NM 과 주소가 동일한 필드명이므로 조인하면 다음과 같다.

