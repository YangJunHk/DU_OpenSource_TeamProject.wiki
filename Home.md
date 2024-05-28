#환경 설정 및 사용 방법
--------------------------
## 사전 작업
[OpenVoice](https://github.com/myshell-ai/OpenVoice) 와 [hangulize](https://github.com/sublee/hangulize) 가 한 폴더 안에 있어야합니다.Clone을 통해 한 폴더 안으로 옮겨주세요.
## 환경 설정
각각의 오픈소스가 제 기능을 다 하여야 합니다.
### [OpenVoice 환경설정 in Visual Studio Code](https://github.com/Alienpups/OpenVoice/blob/main/docs/USAGE_WINDOWS.md)
### [hangulize 환경설정](https://github.com/sublee/hangulize/wiki/Windows-%EC%82%AC%EC%9A%A9%EC%9E%90%EB%A5%BC-%EC%9C%84%ED%95%9C-%EB%A7%A4%EB%89%B4%EC%96%BC)

### 폴더에 OpenVoice의 checkpoints, processed, resources 폴더를 복사해서 넣어주십시오.
### TeamProject.py 파일도 폴더에 넣어주십시오

## 설정 완료
### 설정 완료시 폴더 모습
#### 폴더
##### ㄴOpenVoice
##### ㄴhangulize
##### ㄴcheckpoints
##### ㄴprocessed
##### ㄴresources
##### ㄴTeamProject.py

## 원하는 음성으로 발음 파일 만들기
### 원하는 음성을 적용시키는 방법은 2가지가 있습니다.
1. 원하는 음성을 녹음한 파일을 폴더의 resources 파일 안에 있는 기존 'example_reference.mp3' 파일을 제거하고 같은 이름으로 해서 넣으면 됩니다.
2. 코드에서 '# 참조 음성 파일로부터 대상 스타일 음성 임베딩 추출' 부분의 'reference_speaker'변수의 값을 원하는 위치의 파일로 설정하면 됩니다.

## 음성 파일
* 음성 파일은 폴더 안에 생기는 outputs라는 이름의 폴더에 'output_en_default'이름으로 저장됩니다. 이름을 변경하고 싶으시면 '# 영어 음성 생성 및 변환 (기본 스타일)' 부분의 이름을 변경하시면 됩니다.