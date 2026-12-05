# paper-blocks-config

Repo cấu hình (GitOps) cho ứng dụng Paper Blocks. **Công khai, nên tuyệt đối không có secret ở đây.**

| File | Vai trò |
|---|---|
| `values-prod.yaml` | Giá trị của môi trường prod: tag image, cờ tính năng. CI sửa đúng dòng `tag` khi có bản phát hành mới |
| `apps/paper-blocks.yaml` | ArgoCD `Application` trỏ tới chart ở repo `paper-blocks` và values ở repo này |

Luồng: CI đẩy image lên Docker Hub, sửa `tag` trong `values-prod.yaml`, commit. ArgoCD thấy commit mới và đồng bộ lên cụm.
Quay lui = revert commit đó.

Secret (`JWT_SECRET`, mật khẩu, `GITHUB_CLIENT_SECRET`) nằm trong Secret `paper-blocks-secrets` của namespace `paper-blocks`, tạo bằng `kubectl`, không đi qua git.
