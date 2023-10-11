 평소 병원을 자주 가는 편이라 부산에 위치해 있는 종합병원에 대해 알아두면 유용할 것 같아 찾아보게 되었습니다.

1. shp파일 가져오기
 국가공간정보포털(https://www.nsdi.go.kr/lxportal/?menuno=2971&duplicateLogin=true)에 접속하여 '행정구역시군구_경계'를 검색하여 부산지역을 다운로드 받았습니다.
 
![image](https://github.com/SeoSeona/seona/assets/144021445/10eb6997-1490-4c63-bfd4-b6242cd02c03)

 기본 map은 openstreetmap을 사용하였고 다운받은 shp파일을 QGIS로 불러왔습니다.

![image](https://github.com/SeoSeona/seona/assets/144021445/7f91277d-539c-41dc-a154-f66be2172994)

2.spread sheet파일 가져오기
 공공데이터포털(https://www.data.go.kr/)에 접속하여 CSV파일로 된 '부산광역시_종합병원 현황'자료를 다운로드 받았습니다. 

![image](https://github.com/SeoSeona/seona/assets/144021445/14134b2c-c99e-4b88-a525-5038e04563ea)

 총 객체의 수는 28개입니다.

 ![image](https://github.com/SeoSeona/seona/assets/144021445/b9a3c96e-9b78-4b2f-8aaf-1cbc5bf37d8f)

3. QGIS에 spreadsheet불러오기

![image](https://github.com/SeoSeona/seona/assets/144021445/fba383b7-d716-41da-b8f1-4c9adca2c993)

![image](https://github.com/SeoSeona/seona/assets/144021445/32dacb62-4f35-4e9b-9561-60f810e79714)

4. 그림자료 다운로드받기
 네이버 지도에서 '부산 종합병원'을 검색하여 뜨는 지도그림을 사용하였습니다.

![image](https://github.com/SeoSeona/seona/assets/144021445/c5f15f69-2e82-4fad-b7dd-377adad4d742)

5. 지오레퍼런스 하기
 래스터에 지오레퍼런서를 눌려 지도그림을 불러와 GCP 테이블을 11개 찍었습니다.

![image](https://github.com/SeoSeona/seona/assets/144021445/3332a625-b8d3-404a-89ee-c74651e9a4cd)

 이후 지오레퍼런싱을 실행하였습니다.

![image](https://github.com/SeoSeona/seona/assets/144021445/10970f83-c812-44da-8ca9-ba512e7a3bf7)

