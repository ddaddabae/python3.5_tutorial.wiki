# Pycon에서 흥미로웠던 발표

## 나의 사진은 내가 지난 과거에 한 일을 알고 있다
* 발표자: [아프리카TV 최규민](https://www.pycon.kr/2016apac/program/speaker/goodvc78)
* 발표자료 링크: [슬라이드](http://www.slideshare.net/ssuser2fe594/ss-64974166), [pdf](https://github.com/pythonkr/pyconapac-2016-files/raw/master/20160813-105-3-ChoiKyumin.pdf)
* 간단한 정리
  - QS: Quantity of Self (자아 정량화) 소개: 개인의 모든 일상을 측정하고 숫자로 표현
  - 발표는 자아 정랼화의 수단으로 사진 데이터 분석을 시도하심
  - QS 덕질 사례:
    - 자신의 잠 패턴으로 수명 효율을 계산
    - 운동 시간 및 난이도로 칼리로 소모를 계산
    - 스스로 만든 PC 모니터링 agent로 일의 생산성을 측정
    - 아웃룩 이메일 데이터로 업무상 연관 관계 측정
    - 그리고 발표: 스마트폰으로 찍은 사진으로 생활 반경 측정
  - 사진촬영의 빈도 시각화: 시각화 calmap 패키지로 github의 커밋 히트맵 같이 나옴 ㅎㅎ
  - 이외 사용 도구 및 패키지: pandas, seaborn 패키지, ipyleaflet 의 map 모듈, Face++ Vision API, Google Vision API, Google의 Geocoding API, 등등..
  - 사진 촬영 위치, 인물의 미소 정도, 나이 예측 등등으로 사진을 정렬하고 분석!
* 느낀 점: 
  - 나도 꼭 사진이 아니더라도 뭔가 나를 측정하는 시도 해보고 싶다 ㅎㅎㅎㅎ
  - 라이브러리가 정말 많으므로 찾아서 열심히 사용하면 모든 건 가능하다라는 느낌 ㅎ
  - 파이썬은 '한 번 해볼까?'를 정말 실현할 수 있는 언어가 아닐까..


## Creating AI chat bot with Python 3 and Tensorflow
* 발표자: [Textcube 신정규](https://www.pycon.kr/2016apac/program/speaker/inureyes)
* 발표자료 링크: [슬라이드](https://speakerdeck.com/inureyes/building-ai-chat-bot-using-python-3-and-tensorflow), [pdf](https://github.com/pythonkr/pyconapac-2016-files/raw/master/20160814-102-63-junggyushin.pdf)
* 간단한 정리
  - 목표: 좋아하는 일본 애니메이션의 주인공들과 유사한 톤의 챝봇 만들기
  - 이용 도구: Python3, Tensorflow 0.10RC, 입력으로 전 처리한 일본 애니메이션의 한글 자막
  - 기본적인 챝봇 구성: 문장 입력 -> NLP -> 컨텍스트 분석기 -> 결정 생성기(Decision Maker) -> 응답 생성기 -> 문장 출력
  - 전통적인 챝봇과의 가장 큰 차이: 전 과정에 딥러닝 모델이 들어감 
  - (앞 두 단계에는 syntaxnet과 NLU 뒤 세 단계에는 RNN과 sentence-to-sentence)
  - 한글의 문제는 '조사'가 너무 많고 다양해서 학습이 어렵다는 것
  - 문법 생성 모델과 톤 생성모델을 분리
  - 문장을 -> 문법 분석으로 조사를 제외한 부분을 걸러내고 -> 그걸 다시 새로운 문장으로 만들어 학습시키기를 반복 (data recycling)
  - (트위터 데이터 이용)
  - * sequence-to-sequence 로 tone과 grammer 모델 학습 시킴
  - 그리고 감정, 상식 등 학습시킴
  - 결과는 실제 애니메이션의 주 감정에 따라 약간 우울한 채팅 봇이 만들어짐
  - (좀 엉뚱한 대답도 나오기는 함)
* 느낀 점: 
  - 톤을 학습 시킬 생각을 했다는 것이 신기
  - 언제나 엄청난 양의 데이터 전처리가 필수
  - 학습을 위해 결국 어떻게 데이터를 정의하고 생성했느냐가 관건!
    - 여기서는 문장을 분리해 핵심 키워드만 뽑고, 그 키워드로 다시 다른 톤의 문장을 생성하는 일


## Python으로 IoT, 인지(Cognitive), 머신러닝 삼종세트 활용하기
* 발표자: [Microsoft Korea 김영욱](https://www.pycon.kr/2016apac/program/speaker/youngwook_kim)
* 발표자료 링크: [pdf](https://github.com/pythonkr/pyconapac-2016-files/raw/master/20160813-102-59-KimYoungwook.pdf)
* 간단한 정리
  - 요즘 MS는 open source를 포함한 이종의 도구 및 언어들을 모두 사랑한다고 함
  - 그래서 소개하는 MS의 python IDE - visual studio code (꼭 python 만을 위한 건 아니고 범용)
    - https://code.visualstudio.com/docs?start=true
  - 이건 Python 개발에 필요한 강좌와 링크 그리고 툴과 서비스 구축 방법들을 정리하신 페이지
    - https://github.com/KoreaEva/python.git
  - MS의 cognitive services 소개
    - https://www.microsoft.com/cognitive-services
    - https://www.microsoft.com/cognitive-services/en-us/apis
  - 이외 mqtt, message protocol, Azure/azure-iot-sdks, azure machine learning 소개
    - https://www.captionbot.ai/
    - https://www.celebslike.me/
    - http://www.projectmurphy.net/
    - https://github.com/Azure/azure-iot-sdks
    - https://azure.microsoft.com/ko-kr/services/machine-learning/
* 느낀 점:
  - 엄청난 영업이지만 정말 흥미롭다
  - 이걸 이용해서 만들어 봐도 재미있을듯 ㅎ


## 주피터: 파이썬 노트북, 그리고 파이썬 노트북을 넘어서
* 곧 하나씩 정리할게~


## 검색 로그 시스템 with Python
* 발표자: [카카오 김동문](https://www.pycon.kr/2016apac/program/speaker/dongmoon_kim)
* 발표자료 링크: [pdf](https://github.com/pythonkr/pyconapac-2016-files/raw/master/20160814-102-53-Kimdongmoon.pdf)
* 간단한 정리
  - Daum + Kakao 의 검색 로그를 수집/정제/배포 하는 시스템 구현
  - 요건: 
    1. 작업은 1분내 - 작업이 밀리면 다음 프로세스에 영향을 줌
    2. 트래픽 급증에 유연 - 천재지변이나 TV프로그램으로 인한 단기 폭증, 연예 정치 등 꾸준히 증가폭 유지하는 항목들
    3. 어뷰저 필터링 - 장/단기 데이터분석, 반복행위 유저 제거
  - system:
    1. Collect: scp pull로 구현 -> 성능을 위해 multi-processing 구현
    2. Analyze: 어뷰저 탐색
    3. Filter: 어뷰저제거, 정제된 로그 압축 -> 성능을 위해 multi-processing 구현
    4. Store: 압축파일을 모아 하둡에 upload
  - why python?
    1. 빠른 구현
    2. 풍부한 라이브러리
    3. 시스템 커스터마이징: 자동 재시도, 장애 알림, 장애 복구 등의 기능
    4. 장애 감소
  - vs. logstash, fluentd와 비교 장단점
    - 장점: 안정성, 기능 확장 가능성, 장애감소(Java는 트래픽으로 인한 장애 발생 횟수가 높았음)
    - 단점: streaming, visualization 안되고, PetaByte 처리 못함
  - "python은 사용하기 쉽고 reference가 정말 많음"
* 느낀 점:
  - 검색 질의량이 견딜 수 있는 것 보다 너무 적다는 고백에서 눙물이..ㅜ
  - 성능 개선의 단계를 하나하나 설명해주셔서 좋았으나 ㅎㅎ 현재는 기억이 안난다 허허..


## Python profiling and performance tuning
* 발표자: [Pinterest Joe Gordon](https://www.pycon.kr/2016apac/program/speaker/jogo)
* 발표자료 링크: [pdf](https://github.com/pythonkr/pyconapac-2016-files/raw/master/20160814-103-32-joegordon.pdf)
* 간단한 정리
  * (CPU based 예제로 보여주심)
  * Mix cpu intensive and n/w vound workloads together situation
  * "blocking" 을 하면 시간 개선됨
  * gevent_yield 에서 시간 소모 
  * 분석 툴:
    * call graph 로 분석 (GET v3/)
    * pstats module: to find cpu bound function calls
    * [line profiler to see time consumptions of each code lines](https://github.com/rkern/line_profiler)
    * [sampling profiler(flame graphs)](https://github.com/nylas/nylas-perftools)
      * (예: network, cpu, memory, cooperative multitasking, deepcopy의 비효율성, RPC library thrift로 인한 시간 소모 문제는 binary protocal로 해결 가능함)
  * "Don't guess about the bottlenecks"
* 느낀 점:
  - 파이썬 성능 이슈에 대해서는 많이 들었지만 이유도 잘 모르고 자세히 알려고 하지도 않았던 나를 반성하는 시간
  - 자세히 알려고만 하면 방법이 다 있고 또 많은 사람들이 그 이슈에 대해 개선 방법도 많이 제시해 두었다는 사실
  - 어떤 것이든 문제를 찾고 그 문제를 해결하려고 해야겠다는 다짐 (얼마나 갈까.. 흑)
