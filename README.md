## 1. Difference between StatelessWidget and StatefulWidget

### StatelessWidget

- It does not change after it is created.

- The UI stays the same forever.

- Used when data is fixed.

Example: Text ,Icon ,Image

### StatefulWidget

- It can change during the app’s lifetime.

- The UI updates when data changes.

- Used when something changes on screen.

Example: Counter number, Checkbox, Like button, Form input

## 2. How Flutter uses the Widget Tree to build reactive UIs

- In Flutter, everything is a widget
(text, button, screen, layout… )

- Widgets are arranged in a tree structure called the Widget Tree

What happens when data changes?

Flutter rebuilds only the affected widgets

It does not refresh the whole screen

This makes Flutter apps fast and smooth

## 3. Why Dart is ideal for Flutter’s design goals

Dart is perfect for Flutter because:

- Dart compiles directly to native code

- Apps run very fast on Android & iOS

- You can see UI changes instantly

- No need to restart the app again and again

## Screenshot

![App Screenshot](Output.png)