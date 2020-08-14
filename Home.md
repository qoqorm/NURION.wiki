# Sample Generation Process

## 샘플 위치( GSDC KISTI UI server )
- hdf5샘플 위치 (by 호경): /xrootd_user/hknam/xrootd2/sample4Nurion/2018DAS/Delphes/presel
- delphes 샘플 위치 (by 호경)
noPU: /xrootd_user/hknam/xrootd2/sample4Nurion/2018DAS/Delphes/Jet_correction
PU: /xrootd_user/hknam/xrootd2/sample4Nurion/2018DAS/Delphes/Jetcorrec_32PU

### 환경변수 세팅
CMS software를 사용하기 위하여 먼저 환경변수 세팅을 한다.

- /cvmfs/cms.cern.ch/cmsset_default.sh 
    -> cmssw 환경변수 파일의 위치

- /cvmfs/cms.cern.ch/slc7_amd64_gcc700/cms/cmssw
    -> cmssw 위치

- 환경변수 세팅
source cmsset_default.sh

### CMS software 세팅
데이터를 만들기 위한 프로그램을 설치한다.

- mkdir work
    -> work 디렉토리 만들기
- cd work
    -> work 디렉토리로 이동
- cmsrel CMSSW_10_6_12
    -> CMS software setting
- cd CMSSW_10_6_12/src
    -> 작업 시작을 위해 src 디렉토리로 이동
- cmsenv
    -> CMS 환경변수 세팅



