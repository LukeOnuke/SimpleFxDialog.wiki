 Display native Tray Notification, but with system icons, use MessageType.
**Beware, since it creates a notification it will run even though its "closed" (JavaFx known issue) so use a** `on close request System.exit(0);`
     - param dialogImage The icon, used for awt reasons.
     - param title Title.
     - param text The text in it.
     - param messageType The type of message, makes the coresponding sound and places the system default icon.
     - throws AWTException General exception.
     - throws NotSupportedException When system tray is not supported.