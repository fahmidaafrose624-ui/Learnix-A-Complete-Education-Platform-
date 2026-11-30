.github/workflows/flutter.yml

name: Build Learnix App

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build:
    name: Build Android APK
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable

      - name: Create Flutter Project
        run: |
          flutter create --platforms=android,ios,web --org com.learnix --project-name learnix .
          
      - name: Create Learnix Dashboard
        run: |
          cat > lib/main.dart <<'DART'
          import 'package:flutter/material.dart';

          void main() {
            runApp(const LearnixApp());
          }

          class LearnixApp extends StatelessWidget {
            const LearnixApp({super.key});

            @override
            Widget build(BuildContext context) {
              return MaterialApp(
                debugShowCheckedModeBanner: false,
                title: 'Learnix',
                theme: ThemeData(
                  colorScheme: ColorScheme.fromSeed(
                    seedColor: const Color(0xFF1769C2),
                  ),
                  useMaterial3: true,
                ),
                home: const HomePage(),
              );
            }
          }

          class HomePage extends StatelessWidget {
            const HomePage({super.key});

            final List<Map<String, dynamic>> items = const [
              {'title': 'My Courses', 'icon': Icons.menu_book},
              {'title': 'Video Classes', 'icon': Icons.play_circle},
              {'title': 'Live Classes', 'icon': Icons.live_tv},
              {'title': 'Online Exams', 'icon': Icons.quiz},
              {'title': 'PDF Books', 'icon': Icons.picture_as_pdf},
              {'title': 'Leaderboard', 'icon': Icons.leaderboard},
              {'title': 'Certificates', 'icon': Icons.workspace_premium},
              {'title': 'Student Profile', 'icon': Icons.person},
            ];

            void openSection(BuildContext context, String title) {
              if (title == 'My Courses') {
                showModalBottomSheet(
                  context: context,
                  builder: (context) => ListView(
                    padding: const EdgeInsets.all(20),
                    children: [
                      const Text(
                        'Choose Your Class',
                        style: TextStyle(
                          fontSize: 22,
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                      ...List.generate(12, (index) {
                        final number = index + 1;
                        return ListTile(
                          leading: const Icon(Icons.school),
                          title: Text('Class $number'),
                          onTap: () {
                            Navigator.pop(context);
                            ScaffoldMessenger.of(context).showSnackBar(
                              SnackBar(
                                content: Text('Class $number selected'),
                              ),
                            );
                          },
                        );
                      }),
                    ],
                  ),
                );
              } else {
                ScaffoldMessenger.of(context).showSnackBar(
                  SnackBar(content: Text('$title coming soon')),
                );
              }
            }

            @override
            Widget build(BuildContext context) {
              return Scaffold(
                backgroundColor: const Color(0xFFF3F7FC),
                appBar: AppBar(
                  backgroundColor: const Color(0xFF1769C2),
                  foregroundColor: Colors.white,
                  title: const Text(
                    'LEARNIX',
                    style: TextStyle(
                      fontWeight: FontWeight.bold,
                      letterSpacing: 2,
                    ),
                  ),
                  actions: [
                    IconButton(
                      onPressed: () {},
                      icon: const Icon(Icons.notifications),
                    ),
                  ],
                ),
                body: SingleChildScrollView(
                  padding: const EdgeInsets.all(18),
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      Container(
                        width: double.infinity,
                        padding: const EdgeInsets.all(22),
                        decoration: BoxDecoration(
                          color: const Color(0xFF1769C2),
                          borderRadius: BorderRadius.circular(20),
                        ),
                        child: const Column(
                          crossAxisAlignment: CrossAxisAlignment.start,
                          children: [
                            Text(
                              'Welcome to Learnix!',
                              style: TextStyle(
                                color: Colors.white,
                                fontSize: 23,
                                fontWeight: FontWeight.bold,
                              ),
                            ),
                            SizedBox(height: 10),
                            Text(
                              'Learn. Grow. Succeed.',
                              style: TextStyle(
                                color: Colors.white70,
                                fontSize: 16,
                              ),
                            ),
                          ],
                        ),
                      ),
                      const SizedBox(height: 25),
                      const Text(
                        'Explore Learnix',
                        style: TextStyle(
                          fontSize: 22,
                          fontWeight: FontWeight.bold,
                          color: Color(0xFF15365C),
                        ),
                      ),
                      const SizedBox(height: 15),
                      GridView.builder(
                        shrinkWrap: true,
                        physics: const NeverScrollableScrollPhysics(),
                        itemCount: items.length,
                        gridDelegate:
                            const SliverGridDelegateWithFixedCrossAxisCount(
                          crossAxisCount: 2,
                          crossAxisSpacing: 13,
                          mainAxisSpacing: 13,
                          childAspectRatio: 1.25,
                        ),
                        itemBuilder: (context, index) {
                          final item = items[index];
                          return InkWell(
                            borderRadius: BorderRadius.circular(16),
                            onTap: () => openSection(
                              context,
                              item['title'],
                            ),
                            child: Container(
                              decoration: BoxDecoration(
                                color: Colors.white,
                                borderRadius: BorderRadius.circular(16),
                              ),
                              padding: const EdgeInsets.all(15),
                              child: Column(
                                mainAxisAlignment: MainAxisAlignment.center,
                                children: [
                                  Icon(
                                    item['icon'],
                                    color: const Color(0xFF1769C2),
                                    size: 36,
                                  ),
                                  const SizedBox(height: 12),
                                  Text(
                                    item['title'],
                                    textAlign: TextAlign.center,
                                    style: const TextStyle(
                                      fontWeight: FontWeight.bold,
                                      fontSize: 15,
                                      color: Color(0xFF15365C),
                                    ),
                                  ),
                                ],
                              ),
                            ),
                          );
                        },
                      ),
                      const SizedBox(height: 25),
                      const Center(
                        child: Text(
                          'LEARNIX © 2026',
                          style: TextStyle(color: Colors.grey),
                        ),
                      ),
                    ],
                  ),
                ),
              );
            }
          }
          DART

      - name: Install Dependencies
        run: flutter pub get

      - name: Build APK
        run: flutter build apk --release

      - name: Upload Learnix APK
        uses: actions/upload-artifact@v4
        with:
          name: Learnix-Android-App
          path: build/app/outputs/flutter-apk/app-release.apk
