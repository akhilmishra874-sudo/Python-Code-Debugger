# Python-Code-Debugger
An advanced Python Code Debugger built using Python and Tkinter. It detects syntax errors, runtime errors, displays error line numbers, and provides debugging suggestions through a modern GUI.

import tkinter as tk
from tkinter import scrolledtext
import ast
import traceback

def debug_code():
    code = code_input.get("1.0", tk.END)

    output_box.delete("1.0", tk.END)

    try:
        # Check syntax
        ast.parse(code)

        # Execute trusted local code
        namespace = {}
        exec(compile(code, "<user_code>", "exec"), namespace)

        output_box.insert(tk.END, "Code executed successfully!")

    except SyntaxError as error:
        output_box.insert(
            tk.END,
            f"Syntax Error!\n"
            f"Line: {error.lineno}\n"
            f"Message: {error.msg}"
        )

    except Exception as error:
        output_box.insert(
            tk.END,
            f"Runtime Error!\n"
            f"Type: {type(error).__name__}\n"
            f"Message: {error}\n\n"
            f"Details:\n{traceback.format_exc()}"
        )

def clear_all():
    code_input.delete("1.0", tk.END)
    output_box.delete("1.0", tk.END)

# Main Window
root = tk.Tk()
root.title("Python Code Debugger")
root.geometry("850x650")
root.configure(bg="#101827")

# Heading
heading = tk.Label(
    root,
    text="PYTHON CODE DEBUGGER",
    font=("Arial", 22, "bold"),
    bg="#101827",
    fg="#00D9FF"
)
heading.pack(pady=15)

# Code Label
tk.Label(
    root,
    text="Write Your Python Code:",
    font=("Arial", 13, "bold"),
    bg="#101827",
    fg="white"
).pack(anchor="w", padx=20)

# Code Editor
code_input = scrolledtext.ScrolledText(
    root,
    height=15,
    font=("Consolas", 12),
    bg="#1E293B",
    fg="#00F5D4",
    insertbackground="white"
)
code_input.pack(fill="both", padx=20, pady=10)

# Buttons
button_frame = tk.Frame(root, bg="#101827")
button_frame.pack(pady=10)

tk.Button(
    button_frame,
    text="DEBUG CODE",
    font=("Arial", 12, "bold"),
    bg="#00D9FF",
    fg="black",
    command=debug_code,
    padx=20
).pack(side="left", padx=10)

tk.Button(
    button_frame,
    text="CLEAR",
    font=("Arial", 12, "bold"),
    bg="#EF4444",
    fg="white",
    command=clear_all,
    padx=20
).pack(side="left", padx=10)

# Output Label
tk.Label(
    root,
    text="Debugging Output:",
    font=("Arial", 13, "bold"),
    bg="#101827",
    fg="white"
).pack(anchor="w", padx=20)

# Output Box
output_box = scrolledtext.ScrolledText(
    root,
    height=10,
    font=("Consolas", 11),
    bg="#0B1120",
    fg="#00F5D4"
)
output_box.pack(fill="both", expand=True, padx=20, pady=10)

root.mainloop()



1. Project Features
.Python Code Editor
.Detect Syntax Errors
.Detect Runtime Errors
.Error Line Number
.Error Explanation
.Debugging Suggestions
.Clear Code & Output
.Modern GUI

Python-Code-Debugger/
│
├── main.py
└── README.md
   
