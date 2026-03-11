# Keystroke Dynamics Authentication System

## Overview
This project implements a behavioral biometric authentication system based on keystroke dynamics.  
Keystroke dynamics identifies users based on their unique typing patterns while entering text on a keyboard.

The system captures timing information such as key press duration and time between keystrokes to create a typing profile for a user.

## Features
- Capture user typing patterns
- Extract keystroke timing features
- Analyze typing rhythm
- Verify user identity based on typing behavior

## Concepts Used
- Behavioral Biometrics
- Pattern Analysis
- Data Structures
- Timing Analysis

## Technologies
- C / C++
- Standard libraries for timing and input handling

## How It Works
1. The system records keystrokes while the user types a predefined text.
2. Timing features such as:
   - Key Hold Time
   - Flight Time (time between key releases and presses)
   are extracted.
3. The captured pattern is compared with stored patterns.
4. If the similarity is within a threshold, the user is authenticated.

## Future Improvements
- Apply machine learning for better pattern classification
- Create a graphical user interface
- Support continuous authentication
- Build a larger dataset for training

## Author
Jishu Acharyya  
B.Tech Information Technology  
Indian Institute of Engineering Science and Technology, Shibpur
