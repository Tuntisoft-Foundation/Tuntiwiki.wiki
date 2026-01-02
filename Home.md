Welcome to the Tuntiwiki wiki!

## 1️⃣ getting_started/installation.md

````markdown
# Installation

## Tayo Language
1. Download Tayo from [official link].
2. Extract the archive.
3. Add `tayo` binary to your system PATH.
4. Test installation:
```bash
tayo --version
````

## Tayo Shell

1. Download Tayo Shell from [official link].
2. Extract to preferred folder.
3. Run:

```bash
tayo-shell
```

````

---

## 2️⃣ getting_started/first_program.md
```markdown
# Your First Tayo Program

Create a file `hello.tayo`:
```tayo
print("Hello, Tuntiwiki!")
````

Run it:

```bash
tayo hello.tayo
```

You should see:

```
Hello, Tuntiwiki!
```

````

---

## 3️⃣ syntax/variables.md
```markdown
# Variables in Tayo

```tayo
x = 10
name = "Tuntiwiki"
print(x, name)
````

* Variables are dynamically typed.
* Strings use double quotes.

````

---

## 4️⃣ syntax/functions.md
```markdown
# Functions

```tayo
func greet(name) {
    print("Hello, "+name)
}

greet("Tuntiwiki")
````

* Use `func` keyword to declare functions.
* Curly braces `{}` enclose the function body.

````

---

## 5️⃣ tayo_shell/commands.md
```markdown
# Tayo Shell Commands

- `run <file>`: Execute Tayo file.
- `exit`: Quit the shell.
- `help`: Show command list.
````

---

## 6️⃣ examples/basic_examples.md

````markdown
# Basic Examples

```tayo
# Loop example
for i in 1..5 {
    print(i)
}
````

````

---

## 7️⃣ faq.md
```markdown
# FAQ

**Q:** How do I update Tayo?
**A:** Download the latest release and replace the binary.
````

---

ကဲ ဒီ Markdown files တွေကို GitHub repo `wiki/` folder ထဲသို့ ထည့်ပြီး index.html interface မှာ page list refresh လုပ်လိုက်ရင် စမ်းနိုင်ပါပြီ။

လိုချင်ရင်, ကျွန်တော် **full structure အားလုံးနဲ့ placeholder content** အနေနဲ့ GitHub-ready ဖိုင်တွေကို generate လုပ်ပေးနိုင်ပါတယ်။
