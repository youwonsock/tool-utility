# tool-utility

작업을 편하게 하려고 만든 독립 도구 세 개를 모은 저장소입니다. Unreal 플러그인은 [tool-unreal-plugin](https://github.com/youwonsock/tool-unreal-plugin), Unity Editor 도구는 [tool-unity-editor](https://github.com/youwonsock/tool-unity-editor)에 따로 있습니다. 도구마다 자기 폴더만으로 쓰며, 저장소 루트에서 하는 공통 빌드나 설치는 없습니다.

| 도구 | 해결하는 문제 | 사용 방식 | 지원 OS | 문서 |
| --- | --- | --- | --- | --- |
| Video Tools | 영상에서 일정 간격으로 개별·격자 이미지를 뽑고, 구간 자르기·크롭·회전·배속 같은 편집을 따로 설치할 것 없이 처리합니다. | GUI, MCP 서버(도구 9개) | Windows 10 이상 x64, macOS 15 이상 Apple Silicon | [README](./video-tools/README.md) · [MCP 연결](./video-tools/README.md#mcp-연결) |
| Path Analysis Tools (개발 중) | AI 에이전트가 격자 이미지를 보고 추정한 대상의 이동을 제어점 경로로 계산하고, 게임 씬에 적용할 편집 계획과 적용 결과 검증을 만듭니다. 격자 이미지로는 Video Tools의 추출 결과를 씁니다. | CLI, MCP 서버(`server_info`와 분석 도구 6개) | Windows x64, Mac Apple Silicon | [README](./path-analysis-tools/README.md) |
| Agent Delegation | 현재 대화의 에이전트가 계획과 검수를 맡고, 구현은 Codex·OpenCode·Claude Code·Kilo에 격리된 Git worktree에서 맡긴 뒤, 검증을 거쳐 승인한 커밋만 원래 브랜치에 반영합니다. | Codex·Claude Code 플러그인(MCP 도구 14개) | macOS, Windows (Node.js 22 이상과 Git 필요) | [README](./agent-delegation/README.md) · [운영·복구](./agent-delegation/docs/operations.md) |

Video Tools와 Path Analysis Tools는 Python 런타임을 폴더 안에 함께 넣어 두어(Video Tools는 FFmpeg도 포함) 따로 설치하지 않고 실행합니다. 그래서 저장소를 받으면 약 370MB를 씁니다.
