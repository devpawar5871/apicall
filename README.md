# My Store App 🛍️

A simple Flutter eCommerce application that fetches products from an online API and displays them in a beautiful product list UI.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/edc6889e-e488-4fe0-8804-a17bb0b4fa46" />



---

# Features ✨

- Fetch products from API
- Display product images
- Show product title and price
- Wishlist/Favorite button ❤️
- Dynamic product listing
- Clean Flutter UI

---

# Tech Stack 🚀

- Flutter
- Dart
- HTTP Package
- Fake Store API

---

# Installation ⚙️

## 1. Clone Repository

```bash
git clone https://github.com/your-username/my-store-app.git
```

## 2. Open Project

```bash
cd my-store-app
```

## 3. Install Dependencies

```bash
flutter pub get
```

## 4. Run App

```bash
flutter run
```

---

# Dependencies 📦

Add this in `pubspec.yaml`

```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.2.1
```

Install packages:

```bash
flutter pub get
```

---

# Import HTTP Package

```dart
import 'package:http/http.dart' as http;
```

---

# API Used 🌐

```text
https://fakestoreapi.com/products
```

---

# Project Structure 📁

```text
lib/
 ├── main.dart
 ├── models/
 ├── services/
 ├── screens/
 └── widgets/
```

---

# Widgets Used 🧩

- MaterialApp
- Scaffold
- AppBar
- FutureBuilder
- ListView
- ListTile
- CircleAvatar
- IconButton

---

# API Fetch Example 💻

```dart
Future<void> fetchProducts() async {
  final response = await http.get(
    Uri.parse('https://fakestoreapi.com/products'),
  );

  if (response.statusCode == 200) {
    print(response.body);
  }
}
```

---

# Future Improvements 🔥

- Product details screen
- Add to cart feature
- User authentication
- Firebase integration
- Dark mode
- Search functionality
- Category filters

---

# Author 👨‍💻

Created by Dev Pawar

---

# License 📄

This project is open-source and free to use.
