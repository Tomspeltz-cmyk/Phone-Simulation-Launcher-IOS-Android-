# Phone-Simulation-Launcher-IOS-Android-
Choose a operating System an launch a new phone
import 'package:flutter/material.dart';
import 'package:webview_flutter/webview_flutter.dart';

void main() {
  runApp(MyApp());
}

enum SystemType { ios, android }

class MyApp extends StatefulWidget {
  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  SystemType system = SystemType.ios;
  String screen = "select";
  String pin = "1234";
  bool locked = true;

  List<Map<String, String>> apps = [
    {"name": "Browser", "url": "https://google.com"},
    {"name": "YouTube", "url": "https://youtube.com"},
  ];

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: getScreen(),
    );
  }

  Widget getScreen() {
    switch (screen) {
      case "select":
        return selectScreen();
      case "boot":
        return bootScreen();
      case "setup":
        return setupScreen();
      case "lock":
        return lockScreen();
      case "home":
        return homeScreen();
      case "store":
        return appStore();
      case "messages":
        return messages();
      case "web":
        return webApp();
      default:
        return selectScreen();
    }
  }

  // 1. DEVICE SELECT
  Widget selectScreen() {
    return Scaffold(
      appBar: AppBar(title: Text("Select Device")),
      body: Column(
        children: [
          ElevatedButton(
              onPressed: () {
                system = SystemType.ios;
                screen = "boot";
                setState(() {});
              },
              child: Text("iOS-like")),
          ElevatedButton(
              onPressed: () {
                system = SystemType.android;
                screen = "boot";
                setState(() {});
              },
              child: Text("Android-like")),
        ],
      ),
    );
  }

  // 2. BOOT
  Widget bootScreen() {
    Future.delayed(Duration(seconds: 2), () {
      screen = "setup";
      setState(() {});
    });

    return Scaffold(
      backgroundColor: Colors.black,
      body: Center(
        child: Icon(
          system == SystemType.ios ? Icons.phone_iphone : Icons.android,
          color: Colors.white,
          size: 100,
        ),
      ),
    );
  }

  // 3. SETUP
  Widget setupScreen() {
    TextEditingController ctrl = TextEditingController();

    return Scaffold(
      appBar: AppBar(title: Text("Setup")),
      body: Column(
        children: [
          Text("Enter PIN"),
          TextField(controller: ctrl),
          ElevatedButton(
              onPressed: () {
                pin = ctrl.text;
                screen = "lock";
                setState(() {});
              },
              child: Text("Done"))
        ],
      ),
    );
  }

  // 4. LOCKSCREEN
  Widget lockScreen() {
    TextEditingController ctrl = TextEditingController();

    return Scaffold(
      backgroundColor: Colors.blueGrey,
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text("Locked", style: TextStyle(fontSize: 30)),
            TextField(controller: ctrl),
            ElevatedButton(
                onPressed: () {
                  if (ctrl.text == pin) {
                    screen = "home";
                    setState(() {});
                  }
                },
                child: Text("Unlock"))
          ],
        ),
      ),
    );
  }

  // 5. HOME
  Widget homeScreen() {
    return Scaffold(
      appBar: AppBar(
        title: Text(system == SystemType.ios ? "iOS Home" : "Android Home"),
        actions: [
          IconButton(
              onPressed: () {
                screen = "store";
                setState(() {});
              },
              icon: Icon(Icons.store)),
          IconButton(
              onPressed: () {
                screen = "messages";
                setState(() {});
              },
              icon: Icon(Icons.message)),
          IconButton(
              onPressed: () {
                screen = "select";
                setState(() {});
              },
              icon: Icon(Icons.refresh)),
        ],
      ),
      body: GridView.count(
        crossAxisCount: system == SystemType.ios ? 4 : 5,
        children: apps.map((app) {
          return GestureDetector(
            onTap: () {
              currentUrl = app["url"]!;
              screen = "web";
              setState(() {});
            },
            child: Column(
              children: [
                Icon(Icons.apps, size: 50),
                Text(app["name"]!)
              ],
            ),
          );
        }).toList(),
      ),
    );
  }

  // 6. APP STORE
  Widget appStore() {
    TextEditingController name = TextEditingController();
    TextEditingController url = TextEditingController();

    return Scaffold(
      appBar: AppBar(title: Text("App Store")),
      body: Column(
        children: [
          TextField(controller: name, decoration: InputDecoration(labelText: "Name")),
          TextField(controller: url, decoration: InputDecoration(labelText: "URL")),
          ElevatedButton(
              onPressed: () {
                apps.add({"name": name.text, "url": url.text});
                setState(() {});
              },
              child: Text("Install")),
          ElevatedButton(
              onPressed: () {
                screen = "home";
                setState(() {});
              },
              child: Text("Back"))
        ],
      ),
    );
  }

  // 7. MESSAGES (Fake AI)
  List<String> chat = [];
  Widget messages() {
    TextEditingController msg = TextEditingController();

    return Scaffold(
      appBar: AppBar(title: Text("Messages")),
      body: Column(
        children: [
          Expanded(
              child: ListView(
            children: chat.map((m) => Text(m)).toList(),
          )),
          TextField(controller: msg),
          ElevatedButton(
              onPressed: () {
                chat.add("Me: ${msg.text}");
                chat.add("AI: Hello!");
                setState(() {});
              },
              child: Text("Send")),
          ElevatedButton(
              onPressed: () {
                screen = "home";
                setState(() {});
              },
              child: Text("Back"))
        ],
      ),
    );
  }

  // 8. WEB APP
  String currentUrl = "https://google.com";
  Widget webApp() {
    return Scaffold(
      appBar: AppBar(title: Text("App")),
      body: WebViewWidget(
        controller: WebViewController()
          ..setJavaScriptMode(JavaScriptMode.unrestricted)
          ..loadRequest(Uri.parse(currentUrl)),
      ),
    );
  }
}