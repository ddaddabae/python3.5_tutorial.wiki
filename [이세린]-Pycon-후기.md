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


## Python profiling and performance tuning
* 곧 하나씩 정리할게~


