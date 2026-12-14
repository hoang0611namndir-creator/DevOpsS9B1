# Bài tập 1: Khắc phục sự cố Pipeline CI/CD cơ bản (.gitlab-ci.yml)

## 1. Nội dung file `.gitlab-ci.yml` bị lỗi ban đầu

```yaml
stages:
  build_app

build_job:
  stage: build_app
  script:
    - ./gradlew clean build -x test
```

## 2. Phân tích nguyên nhân lỗi

Khi chạy cấu hình trên trên GitLab Runner mặc định, pipeline gặp sự cố vì các lỗi và thiếu sót sau:

1. **Sai cú pháp khai báo mảng cho `stages` trong YAML:**
   - Trong GitLab CI, từ khóa `stages` bắt buộc phải là một **danh sách (array/list)** các tên giai đoạn.
   - Cách viết `stages:` kèm `build_app` bên dưới mà không có dấu gạch đầu dòng `-` bị hiểu là một chuỗi đơn (`string`) thay vì mảng. GitLab CI sẽ từ chối phân tích file và báo lỗi cú pháp YAML (`stages config should be an array of strings`).

2. **Thiếu khai báo `image` (thiếu môi trường Java JDK và Gradle):**
   - File YAML không chỉ định Docker `image` ở cấp toàn cục hoặc trong `build_job`.
   - Khi chạy trên GitLab Runner mặc định (Docker executor dùng image tối giản không cài sẵn Java, hoặc runner chưa cấu hình JDK), môi trường thực thi không có `java` và các công cụ cần thiết cho Gradle. Khi gọi `./gradlew clean build -x test`, hệ thống sẽ báo lỗi `command not found` hoặc `JAVA_HOME is not set`.

3. **Thiếu cấp quyền thực thi cho Gradle Wrapper (`./gradlew`):**
   - Nếu file `gradlew` được đẩy lên Git từ máy Windows, quyền thực thi (`+x`) trên hệ điều hành Linux (nơi GitLab Runner chạy) có thể bị thiếu, dẫn tới lỗi `./gradlew: Permission denied`.
   - Cần bổ sung lệnh `chmod +x ./gradlew` trước khi chạy build.

## 3. Cấu hình `.gitlab-ci.yml` sau khi khắc phục

```yaml
image: gradle:8-jdk17

stages:
  - build_app

build_job:
  stage: build_app
  before_script:
    - chmod +x ./gradlew
  script:
    - ./gradlew clean build -x test
  artifacts:
    paths:
      - build/libs/*.jar
    expire_in: 1 week
```

### Tóm tắt các điểm đã sửa:
- Thêm `image: gradle:8-jdk17` để cung cấp sẵn môi trường JDK 17 và Gradle.
- Sửa `stages` thành dạng danh sách YAML chuẩn (`- build_app`).
- Thêm `before_script` với `chmod +x ./gradlew` để đảm bảo script Gradle Wrapper có quyền thực thi trên Linux Runner.
- Giữ nguyên câu lệnh build `./gradlew clean build -x test` và bổ sung `artifacts` để lưu file `.jar` đầu ra sau khi build thành công.
