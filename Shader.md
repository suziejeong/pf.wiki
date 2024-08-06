- 3D 컴퓨터 그래픽에서 최종적으로 화면에 출력하는 픽셀의 색을 정해주는 함수
- 그래픽 데이터의 음영과 색상을 계산하여 다양한 재질을 표현하는 방법

렌더링 파이프라인(렌더링 순서)의 흐름

[1단계 : 오브젝트 데이터 받아오기](https://github.com/suziejeong/pf/wiki/%EC%98%A4%EB%B8%8C%EC%A0%9D%ED%8A%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B0%9B%EC%95%84%EC%98%A4%EA%B8%B0)

[2단계 : 정점(Vertex)쉐이더](https://github.com/suziejeong/pf/wiki/%EC%A0%95%EC%A0%90-%EC%89%90%EC%9D%B4%EB%8D%94-(Vertex-Shader))

[3단계 : 래스터라이저(Rasterizer)](https://github.com/suziejeong/pf/wiki/%EB%9E%98%EC%8A%A4%ED%84%B0%EB%9D%BC%EC%9D%B4%EC%A0%80(Rasterizer))

[4단계 : 픽셀쉐이더(Pixel Shader) / 프레그먼트 쉐이더(Fragment Shader)](https://github.com/suziejeong/pf/wiki/%ED%94%BD%EC%85%80-%EC%89%90%EC%9D%B4%EB%8D%94(Pixel-Shader)---%ED%94%84%EB%A0%88%EA%B7%B8%EB%A8%BC%ED%8A%B8-%EC%89%90%EC%9D%B4%EB%8D%94(Fragment-Shader))

정점 데이터 -> 버텍스 쉐이더 (정점 좌표 변환) --정점 위치--> 래스터라이저 --픽셀 위치--> 픽셀 쉐이더 (픽셀 색상 결정) -> 픽셀 색상