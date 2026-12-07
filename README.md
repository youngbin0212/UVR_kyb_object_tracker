# UVR_kyb_object_tracker

HoloLens 2 물체 6DoF 추적.
매 프레임 추적은 기기 안에서 SRT3D(RGB)가 하고, PC 서버는 처음 초기 pose 잡을 때만 쓴다 (SAM3 마스크 → FoundationPose).
2026-09-18 각티슈 데모에 쓴 클라이언트/서버 그대로.

## 폴더

- `client/` : Unity 프로젝트 (UWP, ARM64). `client/native/srt3d_uwp/` 에 srt3d_uwp.dll 소스와 빌드 스크립트
- `server/` : 초기화 서버
  - `init_server.py`, `hl2_capture.py` : 윈도우 conda, HTTP 8002 (기기가 여기로 요청)
  - `sam3_server.py` : WSL conda, ZMQ 5556
  - `fp_server_gxr.py` : FoundationPose 도커 컨테이너, HTTP 8000
  - `patches/foundationpose.patch`, `config/dependencies.lock.yaml` (upstream 커밋), `requirements.txt`
- `mesh/tissue_box/` : 각티슈 텍스처 메쉬 (FoundationPose용)

## 환경

- Unity 2022.3.62f3, Visual Studio 2022 (UWP, ARM64), HoloLens 2 (Research Mode)
- FoundationPose e3d597b, SAM3 f66a251, hl2ss fcc4e84
- SAM3 체크포인트 `sam3.1_multiplex.pt` (Hugging Face에서 승인 후 다운로드)

## 서버 실행

먼저 배치:

- `server/sam3_server.py` → sam3 루트에 복사
- `server/fp_server_gxr.py` → FoundationPose 루트에 복사 (patch 적용, 컨테이너에 `pip install pyzmq`)
- `mesh/tissue_box/textured_meshes/` → `FoundationPose/my_data/tissue_box/textured_meshes/` 로 복사

```powershell
# 윈도우
conda activate my_base
$env:HL2SS_VIEWER = "<hl2ss 경로>\viewer"
$env:HL2_HOST = "<HoloLens IP>"
$env:OBJ_TEXT = "tissue box"
cd server
python init_server.py
```

```bash
# WSL
conda activate sam3
cd <sam3 경로>
python sam3_server.py
```

```bash
# WSL → docker
docker start <container>
docker exec -it <container> bash
cd <FoundationPose 경로>
python fp_server_gxr.py --mesh my_data/tissue_box/textured_meshes/tissue_box_hl2c.obj
```

## 클라이언트 빌드

서버 PC 주소가 export 할 때 앱에 들어간다.

```powershell
# VS Developer PowerShell
$env:WISEUI_INIT_SERVER_URL = "http://<서버 PC IP>:8002"
cd client
& "<Unity 설치 경로>\Editor\Unity.exe" -batchmode -quit -projectPath . -executeMethod BuildScript.BuildUWP -logFile Build/export.log
MSBuild.exe Build/hololens2_wiseui.sln -restore /p:Configuration=Release /p:Platform=ARM64 /p:UapAppxPackageBuildMode=SideloadOnly /p:AppxBundle=Never /p:AppxPackageSigningEnabled=true
```

에디터 메뉴(`Build > Export UWP (ARM64)`)로 export 할 때는 `client/Assets/StreamingAssets/wiseui.runtime.json` 에
`{"initServerUrl":"http://<서버 PC IP>:8002"}` 를 넣어두면 된다.

설치는 Device Portal(`http://<HoloLens IP>`) → Apps 에서 `Build/AppPackages/` 아래 `.msix` 설치.

## 사용

1. 위 「서버 실행」의 `init_server.py`, `sam3_server.py`, `fp_server_gxr.py` 를 모두 켜 둔다.
   HoloLens 에 따로 설치한 hl2ss 앱이 켜져 있으면 끈다 (이 앱과 카메라를 같이 쓸 수 없음).
2. 앱 실행 → 화면 가운데 박스에 물체를 맞추고 핀치.
3. 서버에서 초기 pose 를 받으면 기기에서 추적 시작.

## 물체 바꾸기

아래 세 곳을 같이 바꾼다.

- 클라이언트: `client/Assets/StreamingAssets/srt3d/` 에 `<이름>.obj` + `<이름>.obj.meta.bytes`, `Srt3dTracker.cs` 의 파일명 `tissue_box_hl2c` (3곳)
- 서버 `OBJ_TEXT`
- `fp_server_gxr.py --mesh` (텍스처 있는 메쉬. 텍스처가 없으면 FoundationPose가 회전을 구분 못 함)

메쉬 원점은 bbox 중심에 맞춘다. SRT3D `.meta` 생성은 `client/native/srt3d_uwp/README.md` 5절.
인터페이스와 좌표 규약은 `client/docs/SRT3D_INTERFACE.md`.

## 라이선스

- client 직접 작성 코드는 MIT (`client/LICENSE`). 서드파티 목록은 `client/THIRD_PARTY_NOTICES.md`
- hl2ss 가 Commons Clause 라 상업 판매 불가
- Microsoft MR SDK DLL 2개는 재배포 불가라 뺐다 (빌드에는 필요 없음)
