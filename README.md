Introduction
This program is designed to track and log user activities, including keyboard presses, mouse clicks, and window focus changes. 
It provides a structured way to store and analyze logs with a Graphical User Interface (GUI).

Features and Capabilities
1. Logging Capabilities
   Keyboard Logging: Records every key press along with the active window at the time of the press.
   Mouse Logging: Captures mouse clicks and the window or UI element under the cursor.
   Real-Time Timestamping: Logs events with precise timestamps to track user activity.
2. Log Management
   Automatic Log Storage: Logs are saved in a structured format with a new file created each day or when a log file reaches 100 MB.
   Filtering Out System Events: Ignores software-generated key events to improve accuracy.
3. Graphical User Interface (GUI)
   Multi-Tab Interface:
   Logs Tab: Displays all recorded logs.
   Interactive Log Display:
   The most recently accessed logs are shown in a QListWidget as windows.
   The search bar helps users quickly find logs, with auto-suggestions like Chrome’s search history.
5. Additional Functionalities
   File Selection Dialog: Users can browse and select a specific log file instead of an entire folder.
   Minimize & Close Buttons: Custom minimize and close buttons improve window management.
   
How to Use the Program
1. Launch the Application
   Open the program from its installation folder or shortcut.
   The main window will appear with different sections.

2. Viewing Logs
   Recent logs are displayed as Suggestions in the History Tab.
   
3. Sorting & Searching Logs
   Type in the search bar to find specific logs.
   Click the Browse button to select a log file.

4. Closing the Program
   Click the Close Button (X) to exit.
   All logs will be saved automatically.
