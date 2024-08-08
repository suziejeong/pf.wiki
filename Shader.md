- 3D 컴퓨터 그래픽에서 최종적으로 화면에 출력하는 픽셀의 색을 정해주는 함수
- 그래픽 데이터의 음영과 색상을 계산하여 다양한 재질을 표현하는 방법

**렌더링 파이프라인(렌더링 순서)의 흐름**

정점 데이터 -> 버텍스 쉐이더 (정점 좌표 변환) --정점 위치--> 래스터라이저 --픽셀 위치--> 픽셀 쉐이더 (픽셀 색상 결정) -> 픽셀 색상

[1단계 : 오브젝트 데이터 받아오기](https://github.com/suziejeong/pf/wiki/%EC%98%A4%EB%B8%8C%EC%A0%9D%ED%8A%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B0%9B%EC%95%84%EC%98%A4%EA%B8%B0)

[2단계 : 정점(Vertex)쉐이더](https://github.com/suziejeong/pf/wiki/%EC%A0%95%EC%A0%90-%EC%89%90%EC%9D%B4%EB%8D%94-(Vertex-Shader))

[3단계 : 래스터라이저(Rasterizer)](https://github.com/suziejeong/pf/wiki/%EB%9E%98%EC%8A%A4%ED%84%B0%EB%9D%BC%EC%9D%B4%EC%A0%80(Rasterizer))

[4단계 : 픽셀쉐이더(Pixel Shader) / 프레그먼트 쉐이더(Fragment Shader)](https://github.com/suziejeong/pf/wiki/%ED%94%BD%EC%85%80-%EC%89%90%EC%9D%B4%EB%8D%94(Pixel-Shader)---%ED%94%84%EB%A0%88%EA%B7%B8%EB%A8%BC%ED%8A%B8-%EC%89%90%EC%9D%B4%EB%8D%94(Fragment-Shader))

**빛의 기본 원리**

모니터는 RGB라는 가산혼합으로 색을 표현

가산혼합은 색을 더하면 더할 수록 밝아지며, 모두 더하면 흰색이 됨

**픽셀 쉐이더는 픽셀의 색을 결정하는 코드**

텍스쳐를 받아오거나 색상을 받아오는 등의 일을 숫자로 사칙연산하여 모니터에 출력하는 컬러를 결정함

32비트 용량을 가진 부동소수점인 Float를 통해 숫자를 표현

색을 표현하기 위해 R,G,B 숫자에 255를 나누어서 0 ~ 1 사이의 숫자로 표현

예1) 흰색 (255,255, 255) / 255 = (1.0f, 1.0f, 1.0f)

예2) 검정색 (0, 0, 0) / 255 = (0.0f, 0.0f, 0.0f)

예3) 노란색 (255, 255, 0) / 255 = (1.0f, 1.0f, 0.0f)



