# Giới thiệu về Flutter

## 1. Giới thiệu về Flutter

### 1.1 Flutter
Flutter là một framework mã nguồn mở của Google giúp xây dựng ứng dụng di động, web, và desktop từ một codebase duy nhất. Được phát triển trên ngôn ngữ Dart, Flutter cung cấp một trải nghiệm nhanh chóng với khả năng tùy biến giao diện.

### 1.2 Dart
Dart là ngôn ngữ lập trình được thiết kế bởi Google, tối ưu hóa cho việc phát triển giao diện người dùng (UI). Với cú pháp đơn giản và hiệu suất cao, Dart là ngôn ngữ chính cho Flutter.

### 1.3 Platform
Flutter hỗ trợ đa nền tảng, bao gồm:

#### 1.3.1 Mobile
Flutter có thể tạo ứng dụng cho iOS và Android, giúp giảm chi phí phát triển.

#### 1.3.2 Web
Flutter cũng hỗ trợ phát triển ứng dụng cho web, với các tính năng giống như trên mobile.

---

## 2. Widget

### 2.1 StatelessWidget
`StatelessWidget` là widget không thay đổi trạng thái trong vòng đời của nó, thích hợp cho các widget hiển thị nội dung tĩnh.

### 2.2 StatefulWidget
`StatefulWidget` cho phép lưu trữ và thay đổi trạng thái, thường được sử dụng cho các widget có tính tương tác.

### 2.3 InheritedWidget
`InheritedWidget` là cơ chế truyền dữ liệu xuống các widget con mà không cần truyền trực tiếp, hữu ích cho quản lý trạng thái.

### 2.4 Scaffold
`Scaffold` là widget cung cấp cấu trúc cơ bản của ứng dụng, bao gồm AppBar, BottomNavigationBar, và body.

### 2.5 AppBar
`AppBar` là thanh tiêu đề của ứng dụng, thường đặt ở trên cùng với các nút điều hướng.

### 2.6 BottomNavigationBar
`BottomNavigationBar` giúp điều hướng nhanh giữa các màn hình chính của ứng dụng.

### 2.7 Text
Widget hiển thị văn bản trong Flutter.

### 2.8 Image
Widget hiển thị hình ảnh từ URL hoặc tài nguyên cục bộ.

### 2.9 Container
Widget dùng để chứa các widget khác với khả năng tùy chỉnh kích thước, màu sắc và viền.

### 2.10 Row
Widget sắp xếp các widget con theo hàng ngang.

### 2.11 Column
Widget sắp xếp các widget con theo cột dọc.

### 2.12 Stack
Widget xếp chồng các widget con lên nhau, cho phép hiển thị chồng lấn.

### 2.13 TextField
Widget cho phép người dùng nhập văn bản.

### 2.14 Dialog
Widget hiển thị hộp thoại, thường được sử dụng để thông báo hoặc hỏi xác nhận.

### 2.15 BottomSheet
Widget xuất hiện từ dưới lên, thường dùng để hiển thị menu hoặc hành động.

### 2.16 ListView
Widget hiển thị danh sách cuộn dọc, thích hợp cho dữ liệu lớn.

### 2.17 GridView
Widget hiển thị các item dưới dạng lưới.

### 2.18 CustomScrollView
Widget cho phép tùy biến cuộn dọc với nhiều loại list khác nhau.

---

## 3. User Interaction

### 3.1 GestureDetector
Widget `GestureDetector` cho phép bắt các thao tác của người dùng như chạm, vuốt, và nhấn giữ.

#### 3.1.1 onPress
Xử lý sự kiện nhấn.

### 3.2 InkWell
Widget hiển thị hiệu ứng nhấn cho các widget con bên trong.

### 3.3 DragTarget
Widget hỗ trợ kéo thả, là nơi nhận dữ liệu khi kéo thả.

### 3.4 Draggable
Widget cho phép người dùng kéo widget này sang widget khác.

---

## 4. State

### 4.1 Introduction
Giới thiệu về khái niệm `State` trong Flutter, giúp quản lý dữ liệu động.

### 4.2 State Management
Các phương pháp quản lý trạng thái phổ biến:

#### 4.2.1 Basic
Quản lý trạng thái cơ bản với `setState`.

#### 4.2.2 ChangeNotifier
Sử dụng `ChangeNotifier` để thông báo cho các widget về thay đổi trạng thái.

#### 4.2.3 Provider
Thư viện quản lý trạng thái phổ biến với tính năng Dependency Injection.

#### 4.2.4 BLoC
Mô hình `BLoC` (Business Logic Component) giúp quản lý trạng thái qua các stream.

---

## 5. Navigation

### 5.1 Navigation 1.0
Giới thiệu về `Navigator 1.0`, sử dụng các phương pháp `push` và `pop`.

### 5.2 Navigation 2.0
Phiên bản nâng cao của điều hướng với khả năng kiểm soát mạnh mẽ hơn.

### 5.3 go_router
`go_router` là thư viện giúp điều hướng dễ dàng và hỗ trợ deeplinking.

---

## 6. Networking

### 6.1 REST API
Cách sử dụng REST API trong Flutter.

#### 6.1.1 Basic
Giới thiệu cơ bản về REST API.

#### 6.1.2 API Call
Hướng dẫn gọi API và lấy dữ liệu.

### 6.2 JSON
Cách xử lý JSON trong Flutter.

#### 6.2.1 Parse JSON
Hướng dẫn parse JSON thành các model.

### 6.3 Error Handling
Xử lý lỗi khi kết nối và nhận dữ liệu từ API.

---

## 7. Local Storage

### 7.1 SharedPreferences
Lưu trữ dữ liệu cục bộ nhỏ gọn với `SharedPreferences`.

### 7.2 SQLite, Hive
Lưu trữ dữ liệu phức tạp với `SQLite` hoặc `Hive`.

---

## 8. Firebase

### 8.1 Firebase Initialization
Khởi tạo Firebase trong dự án Flutter.

### 8.2 Google Sign-In with Firebase Authentication
Tích hợp Google Sign-In với Firebase Authentication.

### 8.3 Firestore
Sử dụng Firebase Firestore để lưu trữ dữ liệu động.

---

Each section contains a high-level overview. You can expand each point into detailed explanations, code samples, and images as needed to enrich your documentation. Let me know if you need any specific sections expanded or more details added!
