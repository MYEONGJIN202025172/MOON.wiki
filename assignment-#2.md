1. 한국 내의 shape 파일 다운
 임의의 shape 파일을 다운을 위해 국가공간정보포털 오픈마켓을 클릭합니다.
 그 중 행정구역시군구_경계 대구 자료를 받았습니다.

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/cd4f3193-3df6-4931-94ef-c66931c73128)

레이어 - 레이어 추가 - 벡터 레이어 추가를 눌러 다운 받은 shp 형식 파일을 열고 레이어 좌표계 설정창을 열어 사용자 정의 좌표 korea 2000 / unified CS 설정합니다. 결과는 다음과 같습니다.

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/8e9a10be-90ab-479b-b689-a3a8ac0c6943)


속성 테이블 확인 결과 폰트가 깨지는 것을 확인하고
레이어에서 우클릭 후 속성창 확인 - 데이터 인코딩 란에서 UTF-8을 EUC-KR로 변경 - 이후 속성 테이블 값을 정상적으로 확인하였습니다.

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/f3bb7140-ec0d-48a1-b9e9-7b2429b16402)

결과

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/63e4351a-c47f-4672-bbc4-d8153fe645d8)



2. csv 파일 또는 엑셀 파일 다운

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/835f3778-127f-48cb-a286-81185e550ab5)


공공데이터포털에서 대구광역시_남구_차상위계층현황_20230731 다운 후 속성 테이블 확인

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/66e3ab68-595a-4493-af3b-d44703cc017d)


SGG_NM 과 시군구가 동일한 필드명이므로 조인하면 다음과 같습니다.
위 레이어 shp 파일 속성 조인 클릭 후 + 기호로 들어갑니다.

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/109557e1-1076-4369-bf9a-f69e7bb9abed)
 
![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/532581fe-d98a-482d-a665-eb4916228684)

조인이 되면 위와 같은 결과가 나옵니다. 

3. 지오레퍼런싱
대구 지도 구글 검색, 이미지 파일을 복사하여 지오레퍼런서에서 레스터 파일 불러오기를 합니다. 이미지 파일 위에 gcp를 찍으며 지오레퍼런싱을 합니다.
결과는 다음과 같습니다.



![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/cd1215a4-2ab9-4221-bdb7-b2118636b572)

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/9d860886-9cd1-48c2-bae4-802671bdc8e8)

![image](https://github.com/MYEONGJIN202025172/MOON/assets/144020906/e15b3427-4da2-4fd0-9227-1a29d8d1133a)





