from collections import deque
import datetime

class ChatManager:
    def __init__(self):
        self.message_queue = deque()   # Store incoming messages (FIFO)
        self.undo_stack = []           # Store undone messages
        self.redo_stack = []           # Store redo actions

    def send_message(self, text):
        timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        message = {"text": text, "time": timestamp}
        self.message_queue.append(message)
        self.undo_stack.append(message)
        self.redo_stack.clear()  # Reset redo history after new message
        print(f"Message sent: '{text}'")

    def show_history(self):
        if not self.message_queue:
            print("No messages in history.")
            return
        print("\n Chat History:")
        for idx, msg in enumerate(self.message_queue, start=1):
            print(f"{idx}. {msg['text']} ({msg['time']})")

    def undo_message(self):
        if not self.undo_stack:
            print("No messages to undo.")
            return
        message = self.undo_stack.pop()
        self.redo_stack.append(message)
        self.message_queue.remove(message)
        print(f"Undo: Removed message '{message['text']}'")

    def redo_message(self):
        if not self.redo_stack:
            print(" No messages to redo.")
            return
        message = self.redo_stack.pop()
        self.message_queue.append(message)
        self.undo_stack.append(message)
        print(f"Redo: Restored message '{message['text']}'")


# -------- MENU BASED PROGRAM --------
if __name__ == "__main__":
    chat = ChatManager()

    while True:
        print("\n====== Chat Message History Manager ======")
        print("1. Send Message")
        print("2. Show Chat History")
        print("3. Undo Last Message")
        print("4. Redo Last Message")
        print("5. Exit")

        choice = input("Choose option: ")

        if choice == "1":
            text = input("Enter your message: ")
            chat.send_message(text)

        elif choice == "2":
            chat.show_history()

        elif choice == "3":
            chat.undo_message()

        elif choice == "4":
            chat.redo_message()

        elif choice == "5":
            print("Exiting Chat Manager... Goodbye!")
            break

        else:
            print("Invalid choice! Please try again.")
