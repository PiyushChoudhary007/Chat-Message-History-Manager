# Chat-Message-History-Manager
"A Python project that manages chat messages using Queue and Stack. Supports sending, undo, and redo of messages with timestamps. Demonstrates real-world use of data structures in messaging systems."

Overview

The Chat Message History Manager is a Python project that simulates a chat system where users can send, undo, and redo messages.
It combines two key data structures:

Queue – to store messages in the order they are sent (FIFO).

Stack – to handle undo and redo actions (LIFO).

Each message is also stored with a timestamp, making it closer to a real-world chat application.

Features

Send Message – Add a new message with an automatic timestamp.

Show Chat History – View all messages in order.

Undo Last Message – Remove the most recent message.

Redo Last Message – Restore the last undone message.

Exit – Quit the program safely.

How to Run

Clone the repository:

git clone https://github.com/yourusername/chat-message-manager.git
cd chat-message-manager


Run the program:

python chat_message_manager.py
