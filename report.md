# CHƯƠNG 1. GIỚI THIỆU ĐỀ TÀI VÀ CÔNG NGHỆ SỬ DỤNG

## 1.1. Giới thiệu đề tài

### 1.1.1. Bối cảnh và động lực thực hiện

Trong các ứng dụng học máy, việc xây dựng một mô hình có độ chính xác tốt mới chỉ là một phần của quá trình phát triển. Khi đưa mô hình vào sử dụng thực tế, hệ thống còn phải đáp ứng những yêu cầu về quản lý phiên bản, tự động hóa triển khai, giám sát hiệu năng và xử lý sự cố. Nếu các công đoạn này thiếu sự liên kết, việc cập nhật mô hình có thể gây ra sai lệch phiên bản, suy giảm chất lượng dịch vụ hoặc khó khăn khi cần khôi phục hệ thống.

MLOps (Machine Learning Operations) giải quyết những vấn đề trên bằng cách kết hợp Machine Learning với các phương pháp DevOps, hướng đến việc quản lý và tự động hóa toàn bộ vòng đời mô hình, từ huấn luyện, đánh giá đến triển khai và vận hành.

Xuất phát từ nhu cầu đó, đề tài **xây dựng nền tảng MLOps trên Amazon Web Services (AWS)** được thực hiện nhằm nghiên cứu và triển khai một quy trình học máy hoàn chỉnh trên môi trường cloud, đồng thời kiểm chứng khả năng quản lý phiên bản và phát hành mô hình an toàn.

### 1.1.2. Mục tiêu của đề tài

Mục tiêu chính là xây dựng nền tảng MLOps trên AWS, tích hợp các thành phần huấn luyện, quản lý mô hình, triển khai dịch vụ và giám sát thành một quy trình thống nhất.

Các mục tiêu cụ thể bao gồm:

- **Quản lý hạ tầng:** Sử dụng Infrastructure as Code để triển khai môi trường Kubernetes và phân bổ tài nguyên tính toán phù hợp cho từng workload.

- **Tự động hóa huấn luyện:** Thực hiện training trên cloud, theo dõi thí nghiệm, đánh giá chất lượng và quản lý phiên bản mô hình.

- **Triển khai dịch vụ dự đoán:** Đóng gói mô hình thành API và xây dựng quy trình CI/CD kết hợp GitOps.

- **Giám sát và kiểm soát phát hành:** Theo dõi hiệu năng, triển khai canary và hỗ trợ khôi phục phiên bản ổn định khi bản phát hành không đạt yêu cầu.


### 1.1.3. Phạm vi thực hiện

Đề tài sử dụng bài toán dự đoán thời lượng chuyến đi taxi tại New York làm ứng dụng minh họa. Phạm vi triển khai được chia thành bốn giai đoạn:

1. **AWS Infrastructure:** Xây dựng hạ tầng bằng Terraform, triển khai Amazon EKS và cơ chế quản lý tài nguyên Kubernetes.

2. **Training Pipeline & Model Registry:** Huấn luyện mô hình trên cloud, đánh giá chất lượng và quản lý phiên bản bằng MLflow.

3. **Model Serving & CI/CD:** Xây dựng FastAPI, đóng gói container và tổ chức các workflow kiểm thử, huấn luyện, phát hành.

4. **Progressive Delivery & Observability:** Triển khai canary, giám sát hiệu năng và kiểm chứng cơ chế rollback.


Hệ thống được triển khai trong môi trường phát triển và thực nghiệm. Các chức năng như tự động phát hiện data drift, tái huấn luyện liên tục, High Availability và Disaster Recovery toàn diện chưa thuộc phạm vi hiện thực.

## 1.2. Bài toán ứng dụng: Dự đoán thời lượng chuyến đi taxi

### 1.2.1. Mô tả bài toán

Bài toán **NYC Taxi Trip Duration Prediction** nhằm dự đoán thời lượng của một chuyến taxi dựa trên khu vực đón khách, khu vực trả khách và thời điểm bắt đầu chuyến đi. Đây là bài toán hồi quy (Regression), với đầu ra là thời gian di chuyển dự kiến tính bằng phút.

Mô hình chỉ sử dụng những thông tin có thể biết trước khi chuyến đi diễn ra. Các thuộc tính phát sinh sau khi kết thúc chuyến đi, chẳng hạn thời điểm trả khách hoặc giá cước, không được sử dụng làm đặc trưng đầu vào nhằm tránh hiện tượng rò rỉ dữ liệu (Data Leakage).

Trong đề tài, bài toán đóng vai trò ứng dụng thực tế để kiểm chứng quy trình MLOps, thay vì tập trung phát triển một hệ thống dự đoán giao thông chuyên biệt.

### 1.2.2. Dữ liệu và quá trình chuẩn bị

Đề tài sử dụng bộ dữ liệu **Yellow Taxi Trip Records** do New York City Taxi and Limousine Commission (NYC TLC) công bố. Dữ liệu gồm các bản ghi chuyến đi với thông tin thời gian, khu vực đón/trả khách và những thuộc tính liên quan.

Sau khi loại bỏ các bản ghi không hợp lệ, hệ thống lấy mẫu xác định với seed bằng 42, tối đa 100.000 bản ghi mỗi tháng. Dữ liệu được chia theo thứ tự thời gian:

|Tập dữ liệu|Khoảng thời gian|Số bản ghi|
|---|---|---|
|Training|01–02/2025|200.000|
|Validation|03/2025|100.000|
|Testing|04/2025|100.000|
|**Tổng cộng**|**01–04/2025**|**400.000**|

Cách chia này sử dụng dữ liệu quá khứ để huấn luyện và các giai đoạn tiếp theo để đánh giá, hạn chế việc trộn dữ liệu tương lai vào tập huấn luyện.

Thời lượng chuyến đi được tính từ chênh lệch giữa thời điểm trả khách và đón khách, giới hạn trong khoảng 1–180 phút. Mô hình sử dụng năm đặc trưng:

|Đặc trưng|Ý nghĩa|
|---|---|
|`PULocationID`|Mã khu vực đón khách|
|`DOLocationID`|Mã khu vực trả khách|
|`pickup_hour`|Giờ bắt đầu chuyến đi|
|`pickup_day_of_week`|Thứ trong tuần|
|`pickup_month`|Tháng bắt đầu chuyến đi|

Hai mã khu vực được xử lý như đặc trưng phân loại, trong khi các đặc trưng thời gian được trích xuất từ thời điểm đón khách. Dữ liệu được lưu trữ trên Amazon S3 để phục vụ quá trình huấn luyện trên cloud.

### 1.2.3. Mô hình và phương pháp đánh giá

Đề tài sử dụng **LightGBM (Light Gradient Boosting Machine)**, một thuật toán Gradient Boosted Decision Trees phù hợp với dữ liệu dạng bảng và hỗ trợ đặc trưng phân loại.

Để đánh giá chất lượng, hệ thống sử dụng mô hình baseline dự đoán theo trung vị thời lượng chuyến đi của tập huấn luyện. Kết quả LightGBM được đánh giá bằng hai chỉ số:

- **MAE (Mean Absolute Error):** Sai số tuyệt đối trung bình giữa giá trị dự đoán và thực tế, được sử dụng làm chỉ số đánh giá chính.

- **RMSE (Root Mean Squared Error):** Căn bậc hai của sai số bình phương trung bình, giúp phản ánh rõ hơn các trường hợp có sai số lớn.


Quá trình lựa chọn mô hình dựa trên tập validation, trong khi tập test được sử dụng để đánh giá sau kiểm duyệt. Kết quả validation cũng là cơ sở cho **Validation Gate** quyết định một mô hình ứng viên có đủ điều kiện đăng ký phiên bản mới trong Model Registry hay không.

Quy trình huấn luyện được trình bày tại Chương 3 và kết quả đánh giá được phân tích tại Chương 4.

## 1.3. Công nghệ sử dụng và quyết định thiết kế

Các công nghệ được lựa chọn theo vai trò trong vòng đời MLOps, kết hợp dịch vụ AWS với các công cụ mã nguồn mở nhằm đáp ứng yêu cầu triển khai, tự động hóa và giám sát hệ thống.

### 1.3.1. Nhóm hạ tầng và điều phối tài nguyên

|Công nghệ|Vai trò|
|---|---|
|**AWS**|Cung cấp môi trường cloud và các dịch vụ tính toán, mạng, lưu trữ|
|**Terraform**|Quản lý hạ tầng theo mô hình Infrastructure as Code|
|**Amazon EKS / Kubernetes**|Điều phối container và các workload của hệ thống|
|**Karpenter**|Tự động cấp phát và thu hồi EC2 node theo nhu cầu|
|**Amazon S3 / ECR / EBS**|Lưu trữ datasets, model artifacts, container images và dữ liệu bền vững|

Terraform đảm nhiệm việc quản lý tài nguyên AWS, trong khi Kubernetes tổ chức và vận hành các thành phần ứng dụng.

Hệ thống sử dụng **EC2 Spot cho training workloads** nhằm tối ưu chi phí đối với các tác vụ có thời gian thực thi hữu hạn, đồng thời sử dụng **On-Demand cho model serving** để hạn chế gián đoạn do thu hồi Spot.

### 1.3.2. Nhóm huấn luyện, quản lý mô hình và serving

|Công nghệ|Vai trò|
|---|---|
|**Python / LightGBM**|Tiền xử lý dữ liệu và huấn luyện mô hình|
|**MLflow Tracking**|Theo dõi tham số, metrics và artifacts của các thí nghiệm|
|**MLflow Model Registry**|Quản lý phiên bản, trạng thái phê duyệt và alias `champion`|
|**PostgreSQL**|Lưu trữ metadata của MLflow|
|**FastAPI**|Cung cấp HTTP API cho dịch vụ dự đoán|

MLflow giúp liên kết mỗi phiên bản mô hình với kết quả huấn luyện và thông tin nguồn, hỗ trợ việc truy vết và so sánh các thí nghiệm.

Mô hình được phê duyệt sẽ được đóng gói cùng ứng dụng FastAPI thành container image, bảo đảm phiên bản phục vụ gắn với một bản phát hành xác định.

### 1.3.3. Nhóm CI/CD, triển khai và giám sát

|Công nghệ|Vai trò|
|---|---|
|**GitHub Actions**|Tự động kiểm thử, huấn luyện và phát hành|
|**AWS IAM / OIDC**|Xác thực và phân quyền cho các workflow truy cập AWS|
|**Argo CD**|Đồng bộ ứng dụng trên Kubernetes theo cấu hình GitOps|
|**Argo Rollouts**|Triển khai canary và kiểm soát quá trình phát hành|
|**AWS Application Load Balancer**|Phân phối lưu lượng giữa stable và canary|
|**Prometheus / Grafana**|Thu thập, truy vấn và trực quan hóa metrics|
|**k6**|Tạo tải HTTP và đánh giá hiệu năng dịch vụ|

GitHub Actions đảm nhiệm các quy trình CI/CD, còn Argo CD đồng bộ trạng thái hệ thống theo cấu hình được quản lý trong Git. Argo Rollouts kết hợp ALB và Prometheus để triển khai canary và đánh giá phiên bản mới trước khi chuyển toàn bộ lưu lượng.

Một quyết định thiết kế quan trọng là **tách biệt kiểm duyệt chất lượng mô hình và kiểm duyệt bản phát hành**. Mô hình được Validation Gate phê duyệt chưa đồng nghĩa có thể đưa ngay vào phục vụ; phiên bản mới còn phải đáp ứng các điều kiện vận hành trong quá trình triển khai.

Cách tổ chức này giúp nền tảng kiểm soát cả chất lượng dự đoán và rủi ro phát hành mô hình.


# CHƯƠNG 2. KIẾN TRÚC HỆ THỐNG

## 2.1. Kiến trúc tổng thể

### 2.1.1. Tổ chức các thành phần hệ thống

Nền tảng MLOps được triển khai trên AWS, sử dụng Amazon EKS để điều phối các thành phần ứng dụng. Kiến trúc kết hợp dịch vụ cloud với các công cụ mã nguồn mở, tổ chức thành bốn nhóm chức năng chính:

|Nhóm chức năng|Thành phần chính|Trách nhiệm|
|---|---|---|
|**Infrastructure**|Terraform, AWS VPC, EKS, Karpenter, S3, ECR, EBS|Quản lý hạ tầng, tài nguyên tính toán và lưu trữ|
|**Training & Registry**|LightGBM, Kubernetes Job, MLflow, PostgreSQL|Huấn luyện, đánh giá và quản lý phiên bản mô hình|
|**Delivery & Serving**|GitHub Actions, Argo CD, Argo Rollouts, ALB, FastAPI|Phát hành, triển khai và phục vụ mô hình|
|**Observability**|Metrics Server, HPA, Prometheus, Grafana|Giám sát hiệu năng và điều chỉnh tài nguyên|

Các thành phần liên kết thông qua dữ liệu, model artifacts, container images và cấu hình triển khai. Kết quả huấn luyện được quản lý trong MLflow, trong khi phiên bản phục vụ được đóng gói thành container image và triển khai thông qua GitOps.

![[Pasted image 20261117212434.png]]

**[PLACEHOLDER — Hình 2.1: Kiến trúc tổng thể nền tảng MLOps trên AWS]**



### 2.1.2. Quản lý hạ tầng và vận hành

Hạ tầng AWS được quản lý bằng Terraform và chia thành ba lớp có vòng đời độc lập:

- **Bootstrap:** Khởi tạo tài nguyên phục vụ lưu trữ Terraform state.

- **Persistent:** Quản lý các tài nguyên cần duy trì lâu dài như S3 datasets, model artifacts, backups và ECR.

- **Platform:** Triển khai VPC, EKS, IAM và các thành phần hạ tầng phục vụ vận hành Kubernetes.


Cách tổ chức này cho phép quản lý hoặc dừng môi trường thực nghiệm mà không đồng thời xóa những dữ liệu và artifacts cần được bảo toàn.

Trong EKS, Managed Node Group `system` vận hành các dịch vụ nền như MLflow, PostgreSQL và monitoring. Karpenter quản lý hai NodePool riêng biệt: `training-spot` dành cho Kubernetes Training Jobs và `inference-on-demand` dành cho dịch vụ FastAPI. Việc sử dụng Spot cho workload huấn luyện giúp tối ưu chi phí, trong khi On-Demand được ưu tiên cho dịch vụ dự đoán cần hoạt động ổn định.

Hệ thống sử dụng GitHub Actions để thực hiện các workflow kiểm thử, huấn luyện và phát hành. Các workflow truy cập AWS thông qua OIDC kết hợp IAM Role, với quyền hạn được phân tách theo nhiệm vụ.

Đối với ứng dụng serving, GitOps được sử dụng để quản lý trạng thái triển khai. Argo CD theo dõi cấu hình Kubernetes trong repository và đồng bộ các thay đổi lên EKS. Argo Rollouts điều phối quá trình cập nhật phiên bản, trong khi ALB phân phối yêu cầu giữa hai Kubernetes Service: `inference-api` (stable) và `inference-api-canary` (candidate).

Các thành phần giám sát hoạt động song song với dịch vụ dự đoán. Prometheus thu thập request metrics và latency từ FastAPI; Grafana hỗ trợ trực quan hóa các chỉ số. Metrics Server cung cấp dữ liệu CPU cho Horizontal Pod Autoscaler (HPA), cho phép điều chỉnh số lượng Pod phục vụ theo tải.

Trong kiến trúc này, **HPA điều chỉnh số Pod của Rollout**, còn Karpenter quản lý tài nguyên EC2 node. Hai cơ chế phối hợp nhưng đảm nhiệm những cấp độ mở rộng khác nhau.

## 2.2. Luồng dữ liệu và vòng đời mô hình

Hệ thống tổ chức vòng đời mô hình thành hai quy trình chính: **huấn luyện và kiểm duyệt mô hình**, sau đó **phát hành và giám sát phiên bản phục vụ**. Hai quy trình được tách biệt nhằm bảo đảm mô hình đạt yêu cầu về chất lượng dự đoán trước khi được đánh giá khả năng vận hành.

```mermaid
flowchart TB
    DATA["NYC Taxi Dataset<br/>Amazon S3"]
    TRAIN["Training Job<br/>EKS Spot"]
    GATE{"Validation Gate<br/>MAE đạt yêu cầu?"}

    REJECT["Lưu MLflow Run<br/>Không đăng ký version"]
    REG["MLflow Model Registry<br/>Approved Version"]

    RELEASE["Release Workflow<br/>Build Image → ECR"]
    GITOPS["GitOps Commit<br/>Argo CD Sync"]
    CANARY["Smoke Test<br/>Canary 10% → 50%"]
    CHECK{"Canary Analysis<br/>Đạt yêu cầu?"}

    ROLLBACK["Abort + Git Revert<br/>Giữ Champion cũ"]
    SUCCESS["Verify Serving<br/>Promote Champion mới"]

    DATA --> TRAIN --> GATE
    GATE -->|"Không"| REJECT
    GATE -->|"Có"| REG
    REG --> RELEASE --> GITOPS --> CANARY --> CHECK
    CHECK -->|"Không"| ROLLBACK
    CHECK -->|"Có"| SUCCESS
```

**[PLACEHOLDER — Hình 2.2: Luồng dữ liệu và vòng đời mô hình MLOps]**

_Hình thể hiện Dataset → Training → Validation Gate → Model Registry → Release → GitOps → Canary → Serving. Bổ sung các nhánh candidate bị từ chối, phát hành thành công và rollback khi canary không đạt yêu cầu._

### 2.2.1. Huấn luyện và quản lý mô hình

Dữ liệu NYC Taxi được kiểm tra và lưu trên Amazon S3. Khi Training workflow được kích hoạt, Kubernetes Job trên Spot node thực hiện tiền xử lý, huấn luyện LightGBM và ghi nhận kết quả vào MLflow. Metadata được lưu trong PostgreSQL, còn model artifacts được lưu trên S3.

Sau huấn luyện, **Validation Gate** so sánh chất lượng candidate với mô hình tham chiếu trên cùng tập validation. Nếu không đạt yêu cầu, kết quả thí nghiệm vẫn được lưu nhưng không tạo phiên bản Registry mới. Ngược lại, candidate đạt yêu cầu sẽ được đăng ký và phê duyệt trong MLflow Model Registry.

Quy trình huấn luyện không tự động triển khai mô hình hoặc thay đổi alias `champion`. Việc cập nhật phiên bản phục vụ được kiểm soát thông qua Release workflow độc lập.

### 2.2.2. Phát hành và kiểm soát phiên bản phục vụ

Release workflow tiếp nhận một phiên bản mô hình đã được phê duyệt, xác minh thông tin và đóng gói model cùng ứng dụng FastAPI thành Docker image. Image được lưu trên Amazon ECR và tham chiếu bằng digest trong GitOps manifests. Argo CD đồng bộ cấu hình mới, sau đó Argo Rollouts điều phối quá trình triển khai.

Trước khi nhận lưu lượng, candidate phải vượt qua bước kiểm tra trạng thái và danh tính bản phát hành. Hệ thống tiếp tục phân chia traffic qua ALB theo các mức **10% → 50%**, đồng thời sử dụng Prometheus để đánh giá tỷ lệ lỗi HTTP 5xx, P95 latency và lưu lượng đến candidate.

Khi các điều kiện được đáp ứng, phiên bản mới được Promotion và workflow xác minh trạng thái phục vụ trước khi cập nhật alias `champion`. Nếu candidate bị từ chối, Argo Rollouts thực hiện Abort, đưa traffic trở lại Stable; workflow tiếp tục hoàn nguyên thay đổi GitOps có kiểm soát và giữ nguyên phiên bản champion trước đó.

Cơ chế này hình thành **hai lớp kiểm soát độc lập**: Validation Gate đánh giá chất lượng mô hình, còn Canary Analysis đánh giá khả năng vận hành khi triển khai. Cơ chế rollback tự động hiện được áp dụng cho trường hợp candidate bị từ chối theo các điều kiện xác định, không bao phủ mọi tình huống lỗi của workflow.

Kiến trúc trên là cơ sở để triển khai các thành phần hạ tầng, huấn luyện và phục vụ mô hình. Cách hiện thực cụ thể được trình bày trong Chương 3, trong khi kết quả kiểm chứng và đánh giá hệ thống được tập trung tại Chương 4.




# CHƯƠNG 3. HIỆN THỰC HỆ THỐNG

Chương này trình bày quá trình hiện thực nền tảng MLOps trên AWS, tập trung vào cấu hình hạ tầng, quy trình huấn luyện, triển khai dịch vụ và các cơ chế kiểm soát phát hành. Những kết quả kiểm chứng và đánh giá hiệu năng được trình bày riêng trong Chương 4.

## 3.1. Triển khai hạ tầng AWS và Kubernetes

### 3.1.1. Quản lý hạ tầng bằng Terraform

Hạ tầng được triển khai bằng Terraform, với mã nguồn tổ chức trong thư mục `infra/terraform/`. Ba lớp Bootstrap, Persistent và Platform được quản lý bằng các Terraform root module riêng biệt nhằm phân tách vòng đời tài nguyên và hạn chế ảnh hưởng đến dữ liệu khi thay đổi môi trường thực nghiệm.

|Lớp|Thành phần hiện thực|Đặc điểm quản lý|
|---|---|---|
|Bootstrap|Terraform state S3 bucket|Khởi tạo state backend, sử dụng local state ban đầu|
|Persistent|S3 datasets, model artifacts, PostgreSQL backups và ECR|Lưu trữ lâu dài, độc lập với vòng đời cluster|
|Platform|VPC, EKS, IAM, Node Group, Pod Identity và add-ons|Quản lý môi trường chạy ứng dụng|

Các S3 bucket thuộc lớp Persistent được cấu hình versioning, mã hóa SSE-S3, chặn public access và sử dụng `prevent_destroy` để tránh bị xóa ngoài ý muốn. Các ECR repository sử dụng immutable image tags nhằm hạn chế việc thay thế nội dung của một phiên bản image đã được phát hành.

Ở lớp Platform, VPC được tổ chức với public và private subnets trên hai Availability Zones, kết hợp NAT Gateway và S3 Gateway Endpoint. Amazon EKS được triển khai trong private subnets; Kubernetes API hỗ trợ private endpoint và public endpoint với danh sách IPv4 `/32` được giới hạn cho truy cập quản trị.

Quá trình triển khai được thực hiện theo thứ tự Bootstrap → Persistent → Platform. Mỗi lớp đều có bước `terraform plan` để kiểm tra thay đổi trước khi áp dụng, hạn chế nguy cơ tạo lại hoặc xóa những tài nguyên cần bảo toàn.

```mermaid

flowchart TB
    ADMIN["GitHub Actions"]
    API["Amazon EKS API"]
    S3[("Amazon S3")]

    subgraph VPC["AWS VPC — 2 Availability Zones"]
        direction TB

        IGW["Internet Gateway"]

        subgraph PUBLIC["Public Subnets"]
            NAT["NAT Gateway"]
        end

        subgraph PRIVATE["Private Subnets"]
            direction LR
            ALB["Internal ALB"]
            SYS["System Nodes"]
            TRAIN["Training Spot"]
            INF["Inference On-Demand"]
        end

        EP["S3 Gateway Endpoint"]
    end

    ADMIN -. "Kubernetes API / CIDR /32" .-> API
    API -. "Cluster management" .-> SYS

    SYS --> NAT --> IGW
    TRAIN --> EP --> S3
    ALB --> INF

```

**[Hình 3.1 – Cấu trúc mạng AWS và EKS]**

_Hình 3.1. Cấu trúc mạng và các thành phần hạ tầng triển khai trên AWS._

### 3.1.2. Điều phối tài nguyên trên Kubernetes

Amazon EKS được sử dụng để triển khai các thành phần ứng dụng dưới dạng Kubernetes workloads. Tài nguyên tính toán được tổ chức thành hai nhóm:

**System workloads:** Managed Node Group `system` sử dụng EC2 On-Demand để vận hành các thành phần nền như Karpenter, Argo CD, MLflow, PostgreSQL và monitoring.

**Application workloads:** Karpenter quản lý hai NodePool chuyên biệt, phân biệt theo loại tác vụ và hình thức cấp phát tài nguyên.

|NodePool|Capacity type|Workload|
|---|---|---|
|`training-spot`|Spot|Kubernetes Jobs huấn luyện mô hình|
|`inference-on-demand`|On-Demand|FastAPI model serving|

Các NodePool được cấu hình bằng `EC2NodeClass`, node labels, taints và tolerations. Training Job có `nodeSelector` tương ứng để được lập lịch lên Spot node, trong khi Pod phục vụ dự đoán sử dụng On-Demand node.

Karpenter có thể cấp phát EC2 khi xuất hiện Pod chưa có tài nguyên phù hợp và thực hiện consolidation khi node không còn workload. Cấu hình `WhenEmpty` kết hợp `consolidateAfter: 1m` được sử dụng để thu hồi các node rỗng, góp phần hạn chế chi phí tài nguyên không sử dụng.

### 3.1.3. Quản lý quyền truy cập

Hệ thống áp dụng AWS IAM, EKS Access Entries và Kubernetes RBAC để phân quyền giữa các thành phần. Các workload truy cập S3 thông qua EKS Pod Identity, tránh lưu AWS access key trực tiếp trong container.

Đối với GitHub Actions, hai IAM Role riêng được cấu hình cho Training và Release workflow. Việc xác thực sử dụng OIDC để nhận credentials tạm thời, đồng thời giới hạn quyền truy cập theo nhiệm vụ.

Các workflow chỉ được thực thi trên nhánh `main` đối với thao tác cloud và sử dụng chung một concurrency group theo cluster. Cơ chế này hạn chế việc hai quy trình cùng thay đổi cấu hình truy cập EKS trong lúc vận hành.

## 3.2. Pipeline huấn luyện và quản lý mô hình

### 3.2.1. Xử lý và chuẩn bị dữ liệu

Pipeline huấn luyện được triển khai trong `src/training/`, kết hợp các module xử lý dữ liệu, tạo đặc trưng, huấn luyện và đánh giá mô hình. Cấu hình dữ liệu và tham số huấn luyện được tách riêng tại `configs/training.yaml`, giúp thay đổi cấu hình thí nghiệm mà không phải chỉnh sửa logic của pipeline.

Dữ liệu NYC TLC được tải theo tháng, kiểm tra SHA256 và đồng bộ lên Amazon S3. Trong quá trình xử lý, hệ thống loại bỏ bản ghi không hợp lệ, tính thời lượng chuyến đi và lấy mẫu xác định theo cấu hình. Việc phân chia train, validation và test được thực hiện theo thời gian như đã trình bày ở Chương 1.

Một điểm quan trọng là logic tạo đặc trưng trong `src/training/features.py` được tái sử dụng cho cả training và inference. Cách tổ chức này giúp thống nhất thứ tự, kiểu dữ liệu và cách biểu diễn các đặc trưng, hạn chế sai lệch giữa dữ liệu huấn luyện và yêu cầu dự đoán thực tế.

### 3.2.2. Huấn luyện mô hình trên EKS Spot

Quy trình huấn luyện trên cloud được thực thi thông qua GitHub Actions workflow `train.yml`. Sau khi kiểm tra cấu hình và quyền truy cập, workflow xây dựng training image, đẩy lên ECR và khởi tạo Kubernetes Job trên EKS.

Training Job thực hiện các bước chính: tải dữ liệu từ S3, tiền xử lý, huấn luyện LightGBM, đánh giá MAE/RMSE và ghi nhận kết quả vào MLflow.

Job được cấu hình với `backoffLimit: 2` và `activeDeadlineSeconds: 7200` nhằm giới hạn số lần thử lại và thời gian thực thi. Tài nguyên được khai báo với CPU request `1200m`, memory request 2 GiB và giới hạn tối đa 2 CPU, 3 GiB RAM.

Việc sử dụng Spot NodePool giúp workload được cấp phát khi cần thiết, thay vì duy trì riêng một EC2 instance cho huấn luyện. Sau khi Job hoàn thành, workflow xác minh kết quả được lưu trong MLflow và thực hiện cleanup tài nguyên tạm.

### 3.2.3. Validation Gate và Model Registry

Sau quá trình huấn luyện, hệ thống sử dụng Validation Gate để quyết định candidate có đủ điều kiện đăng ký phiên bản mới hay không. Logic được hiện thực trong `src/training/gate.py` và `src/training/tracking.py`.

Trước khi so sánh, hệ thống kiểm tra tính tương thích của tập validation, cấu trúc đặc trưng và định nghĩa metric giữa candidate với mô hình tham chiếu. Khi đã có `champion`, mô hình này được sử dụng làm reference; nếu chưa có phiên bản được phê duyệt, hệ thống sử dụng baseline phù hợp.

Điều kiện chấp nhận candidate được xác định như sau:

[  
MAE_{\text{candidate}} \leq MAE_{\text{reference}} \times (1-\delta)  
]

Trong đó, (\delta = 0{,}01) là ngưỡng cải thiện tương đối tối thiểu 1% được khai báo tại `configs/mlflow.yaml`.

Khi candidate không đạt điều kiện, MLflow vẫn lưu thông tin thí nghiệm nhưng không đăng ký model version mới. Ngược lại, candidate đạt yêu cầu sẽ được đăng ký trong Model Registry với trạng thái phê duyệt và metadata tương ứng.

Hệ thống cũng lưu các thông tin như MLflow run ID, dataset identity, source manifest checksum và phiên bản mã nguồn để hỗ trợ truy vết. Alias `champion` không được thay đổi trong quá trình training mà chỉ được cập nhật sau khi bản phát hành vượt qua bước kiểm chứng vận hành.

### 3.2.4. Lưu trữ và khôi phục MLflow

MLflow sử dụng PostgreSQL để lưu trữ metadata của experiments, runs và Model Registry, trong khi model artifacts được lưu trên Amazon S3. Vì hai nhóm dữ liệu được quản lý riêng, việc bảo toàn Registry đòi hỏi duy trì cả database metadata và các artifacts tương ứng.

Cơ chế backup được triển khai trong `deploy/backup/backup.py`, sử dụng `pg_dump` để tạo PostgreSQL dump. Trước khi lưu lên S3, dữ liệu được khôi phục thử vào một database tạm và đối chiếu metadata. Backup được lưu cùng manifest chứa SHA256, kích thước và thông tin snapshot để kiểm tra tính toàn vẹn khi phục hồi.

Quá trình restore sử dụng `pg_restore` với hai tùy chọn `--single-transaction` và `--exit-on-error`, nhằm tránh để lại trạng thái phục hồi một phần khi xảy ra lỗi. Đối với database chính, hệ thống chỉ cho phép restore khi database chưa có dữ liệu, hạn chế nguy cơ ghi đè Registry đang được sử dụng.

Cơ chế này hỗ trợ khôi phục dữ liệu MLflow khi môi trường EKS cần được dựng lại, đồng thời tách vòng đời lưu trữ khỏi vòng đời hạ tầng thực nghiệm.

## 3.3. Triển khai dịch vụ suy luận và quy trình CI/CD

### 3.3.1. Xây dựng dịch vụ suy luận với FastAPI

Sau khi mô hình được huấn luyện và phê duyệt trong MLflow Model Registry, hệ thống cần cung cấp một dịch vụ suy luận để tiếp nhận yêu cầu và trả về kết quả dự đoán. Trong đề tài, nhóm sử dụng **FastAPI** kết hợp với Python 3.12 để triển khai API dự đoán thời lượng chuyến đi của NYC Yellow Taxi.

Mô hình được đóng gói cùng các thành phần cần thiết cho suy luận, bao gồm trọng số, đặc tả đặc trưng và thông tin định danh phiên bản. Khi ứng dụng khởi động, hệ thống kiểm tra tính hợp lệ của gói mô hình và nạp mô hình vào bộ nhớ. Nhờ đó, quá trình xử lý yêu cầu không cần kết nối trực tiếp đến MLflow hoặc Amazon S3 để tải mô hình.

Dịch vụ cung cấp các API chính như sau:

|API|Chức năng|
|---|---|
|`POST /predict`|Tiếp nhận thông tin chuyến đi và trả về thời lượng dự đoán cùng phiên bản mô hình.|
|`GET /healthz`|Kiểm tra tiến trình ứng dụng còn hoạt động.|
|`GET /readyz`|Xác nhận mô hình đã được nạp và dịch vụ sẵn sàng nhận yêu cầu.|
|`GET /model-info`|Cung cấp thông tin phiên bản, nguồn gốc và checksum của mô hình đang phục vụ.|
|`GET /metrics`|Xuất các số liệu vận hành cho Prometheus thu thập.|

Dữ liệu đầu vào được kiểm tra bằng Pydantic, bao gồm mã địa điểm đón, địa điểm trả và thời gian đón khách. Sau khi xác thực, ứng dụng chuyển đổi dữ liệu về định dạng đặc trưng đã sử dụng trong huấn luyện trước khi thực hiện dự đoán.

Dịch vụ được triển khai trên Amazon EKS với các worker node On-Demand, tách biệt với tài nguyên Spot dành cho huấn luyện nhằm duy trì khả năng phục vụ ổn định.

### 3.3.2. Tự động hóa CI/CD bằng GitHub Actions

Nhóm sử dụng GitHub Actions để tự động kiểm tra mã nguồn, huấn luyện và phát hành phiên bản mô hình mới. Quy trình được tổ chức thành ba workflows với trách nhiệm riêng biệt.

|Workflow|Chức năng|
|---|---|
|`ci.yml`|Kiểm thử mã nguồn và cấu hình thuộc Infrastructure, Training, Serving và GitOps.|
|`train.yml`|Huấn luyện trên EKS Spot, kiểm tra kết quả và xác định trạng thái phê duyệt mô hình.|
|`release.yml`|Đóng gói phiên bản được phê duyệt, triển khai và xác minh trước khi cập nhật mô hình phục vụ.|

**Quy trình tích hợp liên tục (CI).** Khi có thay đổi được đẩy lên repository hoặc tạo Pull Request, GitHub Actions thực hiện các nhóm kiểm thử độc lập. Bước tổng hợp chỉ thành công khi cả bốn nhóm kiểm thử đều đạt yêu cầu. Các lần chạy CI trên Pull Request không được cấp quyền thực hiện thao tác lên hạ tầng AWS.

**Quy trình huấn luyện và phát hành tự động.** Đối với thay đổi trên nhánh `main`, hệ thống tiếp tục kiểm tra quyền kích hoạt tự động và xác định liệu các thành phần ảnh hưởng đến quá trình huấn luyện có thay đổi hay không. Việc so sánh dấu vân tay (fingerprint) của mã nguồn với checkpoint đã lưu giúp tránh thực hiện huấn luyện không cần thiết khi chỉ cập nhật tài liệu hoặc thông tin GitOps.

Khi phát hiện thay đổi hợp lệ và CI thành công, `train.yml` được gọi tự động thông qua cơ chế `workflow_call`. Sau huấn luyện, workflow đọc kết quả Validation Gate và xử lý theo hai trường hợp:

- **Rejected:** Ghi nhận kết quả huấn luyện, dừng quy trình phát hành và giữ nguyên mô hình `champion`.

- **Approved:** Chuyển chính xác tên, phiên bản, MLflow run và thông tin kiểm chứng của mô hình sang `release.yml`.

Quy trình này không dựa đơn thuần vào trạng thái thành công của Training workflow để phát hành mô hình. Một phiên huấn luyện hoàn tất về mặt kỹ thuật vẫn có thể bị Validation Gate từ chối.

Ngoài ra, hệ thống sử dụng checkpoint và các bước kiểm tra Git commit SHA để hạn chế việc xử lý trùng lặp hoặc phát hành từ mã nguồn đã lỗi thời. Chế độ kích hoạt thủ công vẫn được duy trì để phục vụ kiểm thử và bảo trì.

### 3.3.3. Đóng gói và triển khai theo GitOps

Trong Release workflow, phiên bản mô hình được phê duyệt được truy xuất từ MLflow Registry và kiểm tra lại thông tin nguồn gốc, trạng thái phê duyệt và tính toàn vẹn của các artifacts.

Sau bước xác minh, hệ thống đóng gói mô hình cùng ứng dụng FastAPI thành Docker image và đẩy lên Amazon Elastic Container Registry (ECR). Image được định danh bằng digest bất biến (`sha256`) nhằm bảo đảm phiên bản triển khai tương ứng với gói mô hình đã được kiểm tra.

Việc cập nhật hệ thống phục vụ được thực hiện theo phương pháp GitOps. Release workflow tạo một Git commit để cập nhật image digest và metadata định danh mô hình trong các Kubernetes manifests. Argo CD theo dõi repository và tự động đồng bộ trạng thái khai báo với các tài nguyên trên EKS.

Cách tổ chức này tách biệt quá trình xây dựng phiên bản triển khai khỏi quá trình áp dụng cấu hình lên Kubernetes. Git trở thành nguồn quản lý trạng thái mong muốn, đồng thời cung cấp lịch sử thay đổi để phục vụ kiểm tra và khôi phục khi cần thiết.

Quy trình phát hành chưa được xem là hoàn tất ngay sau khi Argo CD đồng bộ. Phiên bản mới còn phải vượt qua các bước kiểm tra Canary và xác minh dịch vụ trước khi được cập nhật thành `champion`.

## 3.4. Triển khai Canary, giám sát và tự động mở rộng

### 3.4.1. Triển khai mô hình theo chiến lược Canary

Để hạn chế rủi ro khi phát hành mô hình mới, nhóm sử dụng Argo Rollouts kết hợp với AWS Load Balancer Controller để triển khai theo chiến lược Canary.

Hệ thống duy trì hai nhóm phục vụ:

- **Stable:** Phiên bản đang hoạt động ổn định và tiếp nhận lưu lượng chính.

- **Canary:** Phiên bản ứng viên được triển khai để kiểm tra trước khi thay thế Stable.

Argo Rollouts quản lý quá trình chuyển đổi giữa hai phiên bản thông qua Internal Application Load Balancer (ALB). Quy trình triển khai được cấu hình theo các bước:

|Giai đoạn|Phân bổ lưu lượng|Mục đích|
|---|---|---|
|Smoke Test|Stable 100% — Canary 0%|Kiểm tra readiness, định danh mô hình và khả năng dự đoán của ứng viên.|
|Canary bước 1|Stable 90% — Canary 10%|Quan sát phiên bản mới với một phần lưu lượng.|
|Canary bước 2|Stable 50% — Canary 50%|Tiếp tục đánh giá khi tỷ lệ lưu lượng tăng lên.|
|Promotion|Stable mới 100%|Hoàn tất chuyển đổi sau khi các điều kiện kiểm tra đạt yêu cầu.|

Hai giai đoạn Canary 10% và 50% được cấu hình thời gian tạm dừng là hai phút mỗi giai đoạn. Trong khoảng thời gian này, hệ thống tiếp tục đánh giá các chỉ số vận hành thông qua Prometheus.

Để bảo đảm quá trình đánh giá có lưu lượng phù hợp trong môi trường thử nghiệm, Release workflow tự tạo một Kubernetes Job chạy k6 để gửi yêu cầu đến Internal ALB. Job sử dụng cấu hình 40 RPS, tối đa 20 virtual users và thời lượng giới hạn 600 giây. Workload tạo tải được cô lập trong namespace riêng, có giới hạn tài nguyên và được dọn dẹp khi quy trình phát hành kết thúc.

### 3.4.2. Đánh giá Canary và cơ chế khôi phục

Hệ thống sử dụng Prometheus để thu thập các chỉ số từ dịch vụ FastAPI và Argo Rollouts để thực hiện đánh giá dựa trên các điều kiện đã cấu hình trong `AnalysisTemplate`.

Các tiêu chí kiểm tra chính bao gồm:

|Tiêu chí|Điều kiện chấp nhận|
|---|---|
|Tỷ lệ HTTP 5xx của Canary|Nhỏ hơn 1%.|
|Độ trễ P95 của Canary|Nhỏ hơn 500 ms.|
|P95 so với Stable|Nhỏ hơn `1,5 × P95 Stable + 50 ms`.|
|Tốc độ yêu cầu đến Canary|Tối thiểu 0,2 request/giây.|

Các chỉ số được đánh giá định kỳ trong quá trình triển khai. Việc kiểm tra tốc độ yêu cầu nhằm hạn chế trường hợp kết luận chất lượng mô hình khi lưu lượng quan sát không đủ.

Nếu Canary đáp ứng các điều kiện, Argo Rollouts hoàn tất quá trình chuyển đổi. Release workflow tiếp tục xác minh image đang chạy, trạng thái dịch vụ và thông tin mô hình trước khi cập nhật alias `champion` trong MLflow Registry.

Ngược lại, khi Canary bị từ chối, Argo Rollouts thực hiện Abort để giữ lưu lượng ở phiên bản Stable. Release workflow sau đó sử dụng cơ chế guarded Git revert để hoàn tác commit triển khai ứng viên, với điều kiện trạng thái nhánh Git vẫn phù hợp để hoàn tác an toàn.

Sau khi revert, Argo CD đồng bộ cấu hình được khôi phục và hệ thống kiểm tra lại trạng thái Stable. Việc cập nhật `champion` không được thực hiện đối với ứng viên bị từ chối.

Cơ chế trên áp dụng cho trường hợp Canary được xác định là không đạt yêu cầu. Những tình huống như timeout, thiếu dữ liệu đánh giá hoặc gián đoạn kết nối cần được kiểm tra riêng, không mặc định được xem là đã rollback thành công.

### 3.4.3. Giám sát vận hành và tự động mở rộng

Bên cạnh việc đánh giá Canary, nhóm triển khai hệ thống giám sát dựa trên Prometheus và Grafana.

Prometheus thu thập các chỉ số từ FastAPI, bao gồm số lượng yêu cầu, trạng thái HTTP và thời gian xử lý. Grafana cung cấp dashboard để theo dõi tình trạng hoạt động và quan sát các chỉ số trong quá trình thử nghiệm.

Để điều chỉnh năng lực phục vụ theo tải, hệ thống sử dụng Horizontal Pod Autoscaler (HPA) với cấu hình:

|Tham số|Giá trị|
|---|---|
|Đối tượng mở rộng|`inference-api` Rollout|
|Số replica tối thiểu|1|
|Số replica tối đa|3|
|CPU utilization mục tiêu|60%|
|Thời gian ổn định khi giảm replica|300 giây|

HPA điều chỉnh số lượng Pod dựa trên mức sử dụng CPU, trong khi Karpenter hỗ trợ cung cấp tài nguyên node khi cụm cần thêm năng lực tính toán. Hai cơ chế hoạt động ở các cấp độ khác nhau: HPA quản lý số replica ứng dụng, còn Karpenter quản lý năng lực node của cụm.

Sự kết hợp giữa Canary Deployment, giám sát và tự động mở rộng giúp hệ thống có khả năng kiểm soát chất lượng phiên bản phát hành, theo dõi tình trạng phục vụ và điều chỉnh tài nguyên theo nhu cầu.

Kết quả kiểm chứng các chức năng này, bao gồm quy trình phát hành thành công, các trường hợp từ chối và hành vi mở rộng khi tăng tải, được trình bày trong Chương 4.


# CHƯƠNG 4. THỰC NGHIỆM VÀ ĐÁNH GIÁ KẾT QUẢ

Chương này trình bày kết quả kiểm chứng nền tảng MLOps được triển khai trên AWS, tập trung vào khả năng vận hành hạ tầng, huấn luyện và quản lý mô hình, cung cấp dịch vụ suy luận, giám sát hiệu năng và kiểm soát quá trình phát hành. Các thí nghiệm được thực hiện trên hệ thống thực tế và đối chiếu thông qua giao diện quản lý, kết quả API, GitHub Actions và dữ liệu giám sát.

## 4.1. Kiểm chứng hạ tầng triển khai trên AWS

Hệ thống đã được triển khai thành công trên Amazon EKS tại khu vực `ap-southeast-1`, sử dụng Kubernetes phiên bản 1.36. Cluster `mlops-aws-dev` hoạt động ở trạng thái **Active**, với ba worker nodes thuộc hai nhóm tài nguyên: hai node phục vụ các thành phần hệ thống và một node dành cho dịch vụ suy luận.

Các node sử dụng EC2 `t3.large` On-Demand, trong khi tài nguyên huấn luyện được cấp phát động thông qua Karpenter trên Spot Instances. Quá trình kiểm thử ghi nhận Training Jobs thực thi thành công trên các Spot nodes và các tài nguyên tạm được thu hồi sau khi hoàn tất.

**[H01 – AWS Infrastructure]**

_Hình 4.1. Hạ tầng tính toán và các workloads đang hoạt động trên Amazon EKS._

Tại namespace `mlops`, các thành phần chính gồm PostgreSQL, MLflow và FastAPI inference đều hoạt động ở trạng thái Running. Kết quả này xác nhận các dịch vụ của nền tảng đã được triển khai và vận hành trên hạ tầng AWS thay vì chỉ được kiểm chứng trong môi trường phát triển cục bộ.

## 4.2. Đánh giá quá trình huấn luyện và quản lý mô hình

### 4.2.1. Kiểm chứng Model Validation Gate

Nhóm thực hiện hai trường hợp huấn luyện nhằm kiểm chứng khả năng chấp nhận hoặc từ chối mô hình mới. Các thí nghiệm sử dụng cùng tập dữ liệu đánh giá và duy trì ngưỡng yêu cầu cải thiện tối thiểu **1% Validation MAE** so với mô hình champion hiện tại.

**[H02 – Model Validation Gate: Approved và Rejected]**

_Hình 4.2. Kết quả kiểm duyệt mô hình trong hai trường hợp Approved và Rejected._

**Bảng 4.1. So sánh kết quả Validation Gate**

|Tiêu chí|Approved|Rejected|
|---|---|---|
|Candidate MAE (phút)|3,6445|7,8622|
|Reference MAE (phút)|3,6949|3,6445|
|Reference model|v2|v3|
|Validation Gate|Approved|Rejected|
|Model version mới|v3|Không tạo|
|Release|Thực hiện|Bỏ qua|

Trong trường hợp **Approved**, mô hình ứng viên đạt MAE 3,6445 phút, cải thiện khoảng **1,36%** so với champion v2. Kết quả vượt ngưỡng kiểm duyệt, được đăng ký thành phiên bản v3 và chuyển tiếp sang quy trình phát hành.

Ngược lại, mô hình ở trường hợp **Rejected** có MAE 7,8622 phút, không đáp ứng yêu cầu cải thiện so với champion v3. Hệ thống ghi nhận kết quả huấn luyện nhưng không tạo Registry version mới và tự động bỏ qua Release.

Đáng chú ý, Training workflow trong cả hai trường hợp đều hoàn tất thành công về mặt thực thi. Điều này cho thấy hệ thống phân biệt được **trạng thái thực thi huấn luyện** với **quyết định chất lượng mô hình**, tránh phát hành một mô hình chỉ vì quá trình huấn luyện không gặp lỗi kỹ thuật.

### 4.2.2. Kiểm chứng MLflow Model Registry

**[H03 – MLflow Registry]**

_Hình 4.3. Các phiên bản mô hình được quản lý trong MLflow Model Registry._

MLflow ghi nhận ba phiên bản mô hình đã được phê duyệt, với Validation MAE lần lượt là 3,8372 phút (v1), 3,6949 phút (v2) và 3,6445 phút (v3). Alias `champion` hiện trỏ đến v3 sau khi phiên bản này hoàn tất quá trình phát hành và xác minh dịch vụ.

Đối với mô hình bị từ chối, thông tin huấn luyện vẫn được lưu trong MLflow Tracking để phục vụ truy vết, nhưng không xuất hiện thêm phiên bản trong Registry. Kết quả cho thấy hệ thống duy trì được lịch sử thí nghiệm mà không làm ảnh hưởng đến phiên bản đang phục vụ.

### 4.2.3. Chất lượng dự đoán của mô hình champion

Chất lượng dự đoán của mô hình champion v3 được đánh giá trên tập validation (03/2025) và tập test (04/2025), mỗi tập 100.000 bản ghi, và so sánh với baseline luôn dự đoán bằng trung vị thời lượng chuyến đi của tập huấn luyện (12 phút).

**Bảng 4.2. Chất lượng dự đoán của mô hình champion v3 so với baseline**

|Tập dữ liệu|Mô hình|MAE (phút)|RMSE (phút)|
|---|---|---|---|
|Validation (03/2025)|LightGBM v3|3,6445|6,1944|
|Validation (03/2025)|Baseline trung vị|7,9247|12,6717|
|Test (04/2025)|LightGBM v3|3,8995|6,5652|
|Test (04/2025)|Baseline trung vị|8,4226|13,4526|

LightGBM giảm MAE khoảng **54%** so với baseline trên cả hai tập. MAE trên tập test cao hơn validation khoảng 0,25 phút (khoảng 7%), phù hợp với việc tập test xa hơn về thời gian so với dữ liệu huấn luyện; mức chênh nhỏ cho thấy mô hình không bị phụ thuộc quá mức vào tập validation. RMSE lớn hơn MAE khoảng 1,7 lần, phản ánh vẫn còn một số chuyến đi có sai số lớn. Tập test chỉ được dùng để báo cáo, không tham gia quyết định của Validation Gate.

Số liệu trên được lấy từ kết quả huấn luyện lại v3 với cùng cấu hình, dữ liệu và seed. Do quá trình huấn luyện có tính tất định, Validation MAE thu được trùng khớp với giá trị lưu trong Model Registry (3,6445 phút).

## 4.3. Kiểm chứng dịch vụ suy luận và giám sát vận hành

### 4.3.1. Kiểm chứng FastAPI Model Serving

Dịch vụ FastAPI được kiểm tra thông qua các endpoint `/model-info` và `/predict` trên môi trường EKS.

**[H04 – FastAPI Serving]**

_Hình 4.4. Kết quả truy xuất thông tin mô hình và thực hiện dự đoán qua FastAPI._

API `/model-info` trả về HTTP 200 cùng thông tin mô hình đang phục vụ, bao gồm phiên bản v3, MLflow Run ID, Release ID và các metadata kiểm chứng tương ứng.

Đối với `/predict`, hệ thống xử lý thành công yêu cầu dự đoán thời lượng chuyến đi và trả về kết quả **15,7537 phút**, kèm tên và phiên bản mô hình v3.

Kết quả xác nhận ứng dụng suy luận đã nạp đúng phiên bản được phát hành và có khả năng xử lý yêu cầu thực tế. Thông tin định danh được đối chiếu với MLflow Registry và gói mô hình đã triển khai nhằm bảo đảm tính nhất quán giữa huấn luyện và phục vụ.

### 4.3.2. Kiểm chứng GitOps Deployment

**[H05 – Argo CD GitOps]**

_Hình 4.5. Trạng thái đồng bộ và các tài nguyên Kubernetes được quản lý bởi Argo CD._

Giao diện Argo CD ghi nhận Application `inference-api` ở trạng thái **Synced** và **Healthy**. Các tài nguyên liên quan, gồm Rollout, ReplicaSets, Services, HPA và AnalysisRuns, được quản lý trong cùng Application.

Đối chiếu trạng thái GitOps với hệ thống đang chạy cho thấy phiên bản phục vụ được đồng bộ theo cấu hình lưu trong Git. Sau các thử nghiệm phát hành và khôi phục, Argo CD tiếp tục duy trì trạng thái Healthy với mô hình champion v3.

Kết quả này xác nhận khả năng quản lý trạng thái triển khai và khôi phục cấu hình của cơ chế GitOps đã hiện thực.

### 4.3.3. Đánh giá giám sát và tự động mở rộng

Nhóm sử dụng k6 để tạo lưu lượng HTTP qua Internal ALB nhằm đánh giá khả năng phục vụ và phản ứng của HPA khi tải thay đổi. Các chỉ số request rate được thu thập từ Prometheus, trong khi mức sử dụng CPU và số lượng replica được ghi nhận từ Kubernetes HPA. Dữ liệu lịch sử sau đó được tái hiện trên Grafana thông qua TestData CSV Content để quan sát đồng thời các chỉ số.

**[H06 – Monitoring & HPA]**

_Hình 4.6. Diễn biến thông lượng yêu cầu, mức sử dụng CPU và số lượng replica trong thử nghiệm HPA._

**Bảng 4.3. Kết quả các kịch bản kiểm thử tải**

|Chỉ số|Hiệu chỉnh tải|Tải phát hành thông thường|
|---|---|---|
|Tải yêu cầu (RPS)|100|40|
|Tốc độ xử lý thực tế (RPS)|83,17|39,85|
|Tổng số yêu cầu hoàn thành|14.974|23.913|
|P95 phía client (ms)|603,84|31,63|
|HTTP failures|4|0|
|Dropped iterations|3.026|88|

Hai kịch bản được thực hiện độc lập: thử nghiệm hiệu chỉnh tải sử dụng phiên bản Stable v1 để quan sát HPA, trong khi tải phát hành thông thường được ghi nhận trong quá trình phát hành v1 lên v2.

Các số liệu k6 ghi nhận trong giai đoạn đầu của Phase 3 (khoảng 55.398 yêu cầu) không được sử dụng trong bảng trên. Khi rà soát, nhóm phát hiện biến môi trường `K6_VUS` và `K6_DURATION` ghi đè cấu hình `constant-arrival-rate`, khiến k6 tạo tải bão hòa theo số VU thay vì tốc độ cố định. Sau khi chuyển sang các biến `LOAD_*` riêng của dự án, các phép đo được thực hiện lại với tốc độ yêu cầu xác định như Bảng 4.3.

Ở mức tải 40 RPS, hệ thống đạt tốc độ xử lý thực tế gần với mức yêu cầu, với P95 khoảng 31,63 ms và không ghi nhận HTTP failure trong bài kiểm thử này.

Khi tăng tải lên 100 RPS, tốc độ xử lý thực tế đạt 83,17 RPS, độ trễ P95 tăng đáng kể và xuất hiện các iterations không thể khởi tạo đúng lịch. Thử nghiệm đồng thời ghi nhận bốn phản hồi ELB 502. Kết quả cho thấy hệ thống chưa duy trì được thông lượng mục tiêu 100 RPS trong cấu hình kiểm thử này.

Biểu đồ Grafana cho thấy mức sử dụng CPU tăng vượt ngưỡng mục tiêu 60%, có thời điểm đạt **310% CPU request**. HPA tương ứng điều chỉnh số lượng replica từ **1 lên 3**, sau đó giảm về **1** khi tải kết thúc và hết thời gian ổn định. Diễn biến này xác nhận HPA đã phản ứng với sự thay đổi tải và điều chỉnh số lượng Pod theo cấu hình.

Những kết quả trên xác nhận cơ chế giám sát và tự động mở rộng hoạt động theo thiết kế. Tuy nhiên, thí nghiệm chưa có đối chứng cùng mức tải với số replica cố định, nên chưa kết luận mức cải thiện throughput do riêng HPA mang lại.

## 4.4. Kiểm chứng Canary Deployment và tự động hóa toàn trình

### 4.4.1. Kiểm chứng Canary thất bại và tự động khôi phục

Để đánh giá khả năng xử lý phiên bản không đạt yêu cầu, nhóm thực hiện một Release có kiểm soát trên mô hình v3. Phiên bản Stable giữ nguyên cấu hình, trong khi Canary candidate sử dụng cùng mô hình nhưng bị giới hạn CPU xuống `100m` nhằm tạo ra sự suy giảm hiệu năng khi nhận lưu lượng.

Smoke Test ban đầu thành công, xác nhận candidate có thể khởi động và thực hiện suy luận. Tuy nhiên, khi nhận lưu lượng thực, AnalysisRun ghi nhận hai mẫu P95 lần lượt là **964,31 ms** và **884,37 ms**, vượt ngưỡng cho phép 500 ms.

Các tiêu chí về tốc độ yêu cầu và tỷ lệ lỗi HTTP 5xx tại ứng dụng vẫn đạt yêu cầu. Vì vậy, quyết định từ chối Canary xuất phát từ vi phạm điều kiện độ trễ, không phải lỗi khởi động hoặc thiếu lưu lượng đánh giá.

**[H07 – Failed Canary & Rollback]**

_Hình 4.7. Biến động thông lượng, độ trễ P95 và phân phối lưu lượng ALB khi Canary bị từ chối._

Biểu đồ Grafana cho thấy Canary vẫn tiếp nhận yêu cầu tại bước phân phối 10%, nhưng độ trễ P95 tăng vượt ngưỡng kiểm duyệt. Khi AnalysisRun chuyển sang trạng thái Failed, Argo Rollouts thực hiện **Abort**, đưa lưu lượng trở lại Stable. Release workflow sau đó tự động tạo Git revert commit để hoàn tác cấu hình triển khai ứng viên.

Kết quả xác minh sau khôi phục cho thấy:

- Argo CD trở về trạng thái Synced/Healthy.

- Stable sử dụng lại image và cấu hình CPU ban đầu.

- MLflow champion và phiên bản đang phục vụ vẫn là v3.


Thử nghiệm xác nhận hệ thống có khả năng từ chối một Canary vi phạm điều kiện hiệu năng và khôi phục trạng thái triển khai đã được xác minh. Trường hợp này sử dụng Release workflow được kích hoạt thủ công với cơ chế fault injection, không phải một lần chạy đầy đủ toàn bộ pipeline tự động.

### 4.4.2. Kiểm chứng Canary thành công

Trong trường hợp phát hành thành công, hệ thống thực hiện chuyển đổi từ mô hình v2 sang v3 thông qua các giai đoạn phân phối lưu lượng tăng dần. Candidate được đánh giá bằng Prometheus trong quá trình triển khai trước khi hoàn tất Promotion và trở thành phiên bản Stable mới.

**[H08 – Successful Canary & ALB]**

_Hình 4.8. Thông lượng, độ trễ P95 và quá trình chuyển đổi lưu lượng khi Canary v3 được phát hành thành công._

Kết quả quan sát trực tiếp từ ALB xác nhận các trạng thái phân bổ lưu lượng:

|Giai đoạn|Stable|Canary|
|---|---|---|
|Ban đầu|100%|0%|
|Canary bước 1|90%|10%|
|Canary bước 2|50%|50%|
|Sau Promotion|100%|0%|

Biểu đồ Grafana thể hiện sự thay đổi request rate giữa hai ReplicaSet tương ứng với quá trình chuyển đổi lưu lượng. Các số liệu Prometheus cho thấy tỷ lệ lưu lượng đến Canary ước lượng khoảng **9,59%** và **49,83%** tại hai bước kiểm thử, phù hợp với trọng số định tuyến được cấu hình.

Trong các mẫu đánh giá hợp lệ của AnalysisRun, Canary đạt toàn bộ điều kiện kiểm duyệt. P95 phía server dao động khoảng 24,56–46,67 ms, thấp hơn ngưỡng 500 ms; tỷ lệ lỗi HTTP 5xx của ứng dụng bằng 0. Những mẫu chưa đủ dữ liệu ban đầu được đánh giá lại khi lưu lượng trở nên phù hợp.

Sau khi Canary thành công, hệ thống xác minh trạng thái phục vụ trước khi cập nhật `champion` từ v2 sang v3. Trọng số 100/0 ở bước cuối tương ứng với Stable đã chuyển sang mô hình mới, không phải khôi phục phiên bản cũ.

### 4.4.3. Kiểm chứng quy trình MLOps tự động toàn trình

**[H09 – Automatic E2E Pipeline]**

_Hình 4.9. Kết quả thực thi tự động toàn bộ quy trình CI, Training và Release trên GitHub Actions._

Thử nghiệm end-to-end được kích hoạt từ thay đổi mã nguồn huấn luyện trên nhánh `main`. GitHub Actions thực hiện thành công bốn nhóm kiểm thử Infrastructure, Training, Serving và GitOps, trước khi tự động khởi chạy Training trên EKS Spot.

Khi mô hình v3 vượt Validation Gate, hệ thống tiếp tục thực hiện Release, triển khai Canary và xác minh dịch vụ mà không yêu cầu kích hoạt Training hoặc Release thủ công. Workflow ghi nhận **9/9 jobs thành công**, với checkpoint cuối ở trạng thái `completed`.

Kết quả đối chiếu sau khi hoàn tất cho thấy mô hình được phê duyệt, phiên bản đang phục vụ và alias `champion` đều thống nhất tại v3. Hệ thống đồng thời thu hồi các Training Jobs, traffic Jobs và Spot resources tạm, trong khi các dịch vụ chính tiếp tục hoạt động.

Kết quả này chứng minh chuỗi tự động hóa **CI → Training → Validation → Release → Canary → Promotion** đã được thực thi thành công trên môi trường AWS thực tế.

## 4.5. Ước tính chi phí hạ tầng

Chi phí chủ yếu của nền tảng đến từ các tài nguyên chạy liên tục: EKS control plane và ba node EC2 `t3.large` On-Demand (hai node `system`, một node inference) như đã kiểm chứng ở mục 4.1. Bảng 4.5 ước tính chi phí theo giá On-Demand tại vùng `ap-southeast-1`, tra cứu tháng 11/2026.

**Bảng 4.5. Ước tính chi phí các tài nguyên chạy liên tục**

|Thành phần|Số lượng|Đơn giá (USD/giờ)|Chi phí (USD/giờ)|
|---|---|---|---|
|EKS control plane|1|0,10|0,10|
|EC2 `t3.large` On-Demand|3|0,1056|0,3168|
|**Tổng cộng**| | |**0,4168**|

Nếu duy trì liên tục 24/7, chi phí tương ứng khoảng **300 USD cho 30 ngày**. Ước tính này chưa bao gồm NAT Gateway, ALB, EBS, S3, ECR và chi phí truyền dữ liệu. Training Job chỉ chạy vài phút trên Spot Instances do Karpenter cấp phát và thu hồi, nên chi phí huấn luyện nhỏ so với các node chạy liên tục.

Do phần lớn chi phí đến từ tài nguyên luôn bật, việc tách Terraform thành ba lớp giúp nhóm hủy lớp Platform (VPC, EKS, node) khi không thực nghiệm, trong khi vẫn giữ dữ liệu, model artifacts và images trên S3, ECR với chi phí thấp. Để tham khảo, một endpoint Amazon SageMaker real-time `ml.m5.large` tại cùng vùng có giá 0,144 USD/giờ, nhưng chỉ đảm nhiệm phần phục vụ mô hình, không bao gồm huấn luyện, Model Registry hay cơ chế Canary như nền tảng của nhóm.

## 4.6. Đánh giá tổng hợp

Các thí nghiệm cho thấy nền tảng đã đáp ứng những mục tiêu chính của đề tài, từ triển khai hạ tầng, huấn luyện và quản lý mô hình đến tự động hóa phát hành và giám sát vận hành trên AWS.

Hệ thống đã kiểm chứng thành công hai lớp kiểm soát chất lượng. **Validation Gate** chỉ chấp thuận những mô hình đạt yêu cầu, trong khi **Canary Analysis** đánh giá khả năng vận hành trước khi phát hành. Các thử nghiệm xác nhận cả hai trường hợp: phiên bản đạt yêu cầu được Promotion thành công và phiên bản vi phạm điều kiện hiệu năng bị từ chối, sau đó tự động khôi phục trạng thái Stable.

Bên cạnh đó, quy trình MLOps tự động toàn trình đã được thực thi thành công, kết hợp với khả năng giám sát và điều chỉnh số lượng replica thông qua HPA. Tuy nhiên, các cơ chế mở rộng và khôi phục mới được kiểm chứng trong phạm vi thử nghiệm có kiểm soát, chưa đủ để khẳng định khả năng vận hành ổn định trong mọi tình huống.

Nhìn chung, hệ thống đã chứng minh được tính khả thi của việc tích hợp các công nghệ MLOps thành một nền tảng thống nhất, đồng thời tạo cơ sở cho những cải tiến về độ tin cậy và khả năng vận hành thực tế.

# CHƯƠNG 5. KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN

## 5.1. Kết quả đạt được và hạn chế

Đề tài đã xây dựng và kiểm chứng thành công một nền tảng MLOps trên AWS, tích hợp các thành phần từ huấn luyện, quản lý phiên bản mô hình đến triển khai, giám sát và kiểm soát phát hành. Thông qua bài toán dự đoán thời lượng chuyến đi taxi tại New York, hệ thống đã hiện thực các chức năng chính của vòng đời Machine Learning trên môi trường cloud.

**Về hạ tầng và quản lý tài nguyên**, hệ thống sử dụng Terraform để triển khai và quản lý các dịch vụ AWS, kết hợp Amazon EKS và Karpenter để điều phối tài nguyên tính toán. Việc phân tách Spot Instances cho huấn luyện và On-Demand Instances cho dịch vụ suy luận giúp sử dụng tài nguyên phù hợp với đặc điểm của từng workload.

**Về huấn luyện và quản lý mô hình**, pipeline LightGBM được tích hợp với MLflow để theo dõi thí nghiệm, lưu trữ artifacts và quản lý phiên bản. Validation Gate cho phép tự động đánh giá chất lượng mô hình, chỉ chấp thuận những ứng viên đáp ứng điều kiện đã xác định. Kết quả thực nghiệm xác nhận hệ thống có khả năng phân biệt giữa việc huấn luyện hoàn tất và việc mô hình đủ điều kiện phát hành.

**Về triển khai và vận hành**, nền tảng đã kết hợp FastAPI, GitHub Actions, Argo CD và Argo Rollouts thành một quy trình phát hành có kiểm soát. Hệ thống thực hiện thành công chuỗi tự động hóa toàn trình CI → Training → Release, từ kiểm thử mã nguồn, huấn luyện trên cloud đến triển khai Canary và cập nhật phiên bản phục vụ. Khả năng từ chối bản phát hành không đạt yêu cầu, tự động hoàn tác cấu hình GitOps và duy trì phiên bản Stable đã được kiểm chứng được xác nhận riêng qua một lần Release kích hoạt thủ công có fault injection. Bên cạnh đó, Prometheus, Grafana và HPA hỗ trợ giám sát hiệu năng và điều chỉnh số lượng replica theo tải.

Tuy đạt được các mục tiêu chính, hệ thống vẫn tồn tại một số hạn chế:

- **Khả năng sẵn sàng và khôi phục:** Môi trường thực nghiệm chưa được thiết kế và kiểm chứng theo yêu cầu High Availability toàn diện. PostgreSQL vẫn sử dụng một replica, trong khi cơ chế backup/restore đã được hiện thực nhưng chưa có đánh giá định lượng về thời gian và mức độ mất dữ liệu có thể chấp nhận khi xảy ra sự cố.

- **Độ tin cậy khi phát hành:** Canary và cơ chế rollback đã được kiểm chứng trong các trường hợp xác định, nhưng vẫn ghi nhận lỗi tại ALB trong quá trình chuyển đổi lưu lượng. Hệ thống chưa bảo đảm triển khai không gián đoạn hoặc xử lý tự động mọi tình huống lỗi.

- **Khả năng mở rộng và giám sát:** HPA đã thể hiện khả năng điều chỉnh replica, nhưng chưa có thử nghiệm đối chứng để xác định mức cải thiện thông lượng. Dữ liệu giám sát được lưu trữ ngắn hạn, chưa đáp ứng nhu cầu phân tích và đối chiếu hiệu năng trong thời gian dài.

- **Phạm vi tự động hóa:** Quy trình đã hỗ trợ huấn luyện và phát hành tự động khi có thay đổi mã nguồn phù hợp, nhưng chưa hiện thực cơ chế phát hiện Data Drift và tự động kích hoạt tái huấn luyện dựa trên sự thay đổi của dữ liệu thực tế.

## 5.2. Hướng phát triển

Từ các kết quả và hạn chế trên, đề tài có thể tiếp tục được phát triển theo những hướng chính:

- **Nâng cao tính sẵn sàng và khả năng phục hồi:** Hoàn thiện kiến trúc High Availability, triển khai các thành phần quan trọng trên nhiều Availability Zones và xây dựng chiến lược Disaster Recovery với các chỉ tiêu RPO, RTO cụ thể.

- **Cải thiện giám sát và độ tin cậy khi phát hành:** Bổ sung lưu trữ metrics dài hạn, cảnh báo tự động và kiểm thử thêm các tình huống lỗi Canary. Đồng thời, thực hiện thử nghiệm tải có đối chứng để đánh giá hiệu quả mở rộng của HPA và Karpenter.

- **Hoàn thiện vòng đời MLOps tự động:** Triển khai Data Drift Detection để phát hiện sự thay đổi của dữ liệu, từ đó kích hoạt tái huấn luyện và đánh giá mô hình. Các phiên bản mới tiếp tục được kiểm soát thông qua Validation Gate và Canary Deployment trước khi phát hành.

- **Tăng cường bảo mật:** Hoàn thiện quản lý secrets, phân quyền truy cập và kiểm tra an toàn cho container images cùng các quy trình CI/CD.

Nhìn chung, đề tài đã hoàn thành mục tiêu xây dựng và kiểm chứng một nền tảng MLOps trên AWS trong phạm vi thực nghiệm, tạo cơ sở để tiếp tục phát triển thành hệ thống có độ tin cậy và khả năng tự động hóa cao hơn.

**Mã nguồn:** [`https://github.com/HaiXon231/mlops-platform-aws`](https://github.com/HaiXon231/mlops-platform-aws)
