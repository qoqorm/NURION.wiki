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
데이터를 만들기 위한 CMS software를 설치한다.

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

### Delphes 설치
데이터를 만들기 위한 Delphes 프로그램을 설치한다.

- git clone https://github.com/nurion4hep/DelphesTools
    -> 고정환교수님의 github에서 DelphesTools 소스를 가져옴
- cd DelphesTools
    -> DelphesTools 디렉토리로 이동
- ./install.sh
    -> 설치 파일 실행
- ./DelphesCMSFWLite cards/delphes_card_CMS.tcl ../DELPHES.root /xrootd/store/mc/RunIISummer16MiniAODv2/TTTT_TuneCUETP8M2T4_13TeV-amcatnlo-pythia8/MINIAODSIM/PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6-v1/70000/0A0B93B5-43D0-E611-86C0-0242AC130003.root
    -> 제대로 설치 되었는지 확인(샘플 데이터 만들어보기)
       
