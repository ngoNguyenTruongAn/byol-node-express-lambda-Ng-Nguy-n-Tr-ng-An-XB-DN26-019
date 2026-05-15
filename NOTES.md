# NOTES

## 1. Strategy đã chọn

Mình chọn **Strategy A: serverless-http adapter**.

## 2. Lý do chọn strategy này

Project ban đầu là một ứng dụng **Node.js + Express HTTP server bình thường**, chạy local thông qua `server.js` bằng lệnh:

```bash
npm start
```

Mục tiêu của task là đưa app lên **AWS Lambda** với số dòng code thay đổi ít nhất có thể, đồng thời không làm `app.js` phụ thuộc vào Lambda.

Vì vậy mình chọn `serverless-http` vì:

- Không cần rewrite lại logic Express trong `app.js`.
- Không cần sửa route hiện có.
- Chỉ cần thêm một file entrypoint mới là `lambda.js`.
- Chỉ cần thêm một dependency là `serverless-http`.
- Chỉ cần sửa `Handler` trong `template.yaml` thành `lambda.handler`.
- `app.js` vẫn giữ vai trò là Express app thuần, không import gì từ Lambda adapter.

Cách này phù hợp nhất với yêu cầu: **minimum code/config changes**.

---

## 3. Các thay đổi đã thực hiện

Các file được thêm/sửa:

- Thêm `lambda.js`
- Sửa `template.yaml`
- Sửa `package.json`
- Sửa `package-lock.json`
- Thêm/Cập nhật `NOTES.md`

---

## 4. File `lambda.js`

```js
const serverless = require("serverless-http");
const app = require("./app");

module.exports.handler = serverless(app);
```

File này đóng vai trò là Lambda entrypoint. Nó wrap Express app bằng `serverless-http` để Lambda có thể xử lý request từ API Gateway.

---

## 5. Handler trong `template.yaml`

```yaml
Handler: lambda.handler
```

Ý nghĩa:

- `lambda` là tên file `lambda.js`.
- `handler` là function được export trong file đó.

Vì vậy Lambda sẽ gọi:

```js
module.exports.handler
```

---

## 6. Build và deploy

Lệnh build:

```bash
sam build
```

Lệnh deploy:

```bash
sam deploy --guided --profile workshop-admin --region us-west-2
```

Region sử dụng:

```txt
us-west-2
```

Stack name:

```txt
byol-node-express
```

---

## 7. API Gateway URL

```txt
https://hw8131rv8k.execute-api.us-west-2.amazonaws.com
```

Lấy API URL bằng lệnh:

```bash
aws cloudformation describe-stacks   --stack-name byol-node-express   --region us-west-2   --profile workshop-admin   --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue"   --output text
```

### Evidence deploy thành công
![deploy thành công](./Evidence/deploy%20thành%20công.jpg)
## 8. Smoke test sau khi deploy

### Test route `/`

Lệnh test:

```bash
curl.exe https://hw8131rv8k.execute-api.us-west-2.amazonaws.com
```

Kết quả mong đợi:
![Test route `/`](./Evidence/Test%20route.jpg)

### Test route `/api/hello/Lan`

Lệnh test:

```bash
curl.exe https://hw8131rv8k.execute-api.us-west-2.amazonaws.com/api/hello/Lan
```
Evidence:
![Test route/api/hello/Lan](./Evidence/Test%20route.jpg)

### Test route `/api/echo`

Với PowerShell, dùng `Invoke-RestMethod` để tránh lỗi escape JSON:

```powershell
Invoke-RestMethod `
  -Uri "https://hw8131rv8k.execute-api.us-west-2.amazonaws.com/api/echo" `
  -Method POST `
  -ContentType "application/json" `
  -Body (@{ hi = "there" } | ConvertTo-Json)
```

Kết quả thực tế đã chạy:
![Test route/`/api/echo`](./Evidence/Test%20route3.jpg)

## 9. Đo cold start

Dùng lệnh sau để xem log Lambda:

```bash
sam logs --stack-name byol-node-express --region us-west-2 --profile workshop-admin -t
```
```txt
Init Duration: 328.50 ms
```

Evidence:
![cold start](./Evidence/cold%20start.jpg)

## 10. Tổng kết kết quả

| Hạng mục | Kết quả |
|---|---|
| Strategy | Strategy A - serverless-http adapter |
| Region | us-west-2 |
| Stack name | byol-node-express |
| API Gateway URL | https://hw8131rv8k.execute-api.us-west-2.amazonaws.com |
| Route `/` | OK |
| Route `/api/hello/Lan` | OK |
| Route `/api/echo` | OK |
| Cold start | Init Duration: 328.50 ms |

![lamba](./Evidence/lamba.jpg)
---