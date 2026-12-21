# Daily log

## Day 1 (done Wed Dec 16)

**Built**
- Installed Python 3.12, Git, VS Code and Jupyter: the tools for the whole project.
- Made a public GitHub repo, `from-scratch-ml`: a backup, and proof of my work.
- Made a venv: a separate toolbox for this project, so its packages don't clash with my other projects.
- Made 6 folders: one for each build, plus notes and content.
- Ran `hello.py` and a notebook cell: to check that everything works.
- Wrote `why.md` and 10 questions: to see how far I've come on Jan 31.

**Broke**
- Pasted 3 install commands at once, so only Python installed. Fix: run them one at a time.
- Wrote `print hello.py` and got a SyntaxError. Fix: `print()` needs parentheses.
- Pushed an empty notebook because I hadn't saved it. Fix: Ctrl+S, then commit again.

**Learned**
- Git daily loop: status (look) -> add (pick) -> commit (save on my laptop) -> push (send to GitHub).
- `.gitignore` is a list of files Git skips. It hides `.venv` because that's huge and anyone can rebuild it.
- Check for `(.venv)` in the terminal before running python or pip.
- Old models read one word at a time, which is slow. Attention compares all the words directly.

**Tomorrow's first task**
- Day 2: find the slope of f(x) = 3x^2 - 4x + 5 in Python.



## Day 2 (done Mon Dec 21)

**Built**
- Estimated the derivative of \(f(x) = 3x^2 - 4x + 5\) numerically (\(h = 0.000001\)) at \(x = 3\), \(2/3\), and \(-3\) in Python. Computed partial derivatives for \(d = a \cdot b + c\) by nudging \(a\), \(b\), and \(c\) one at a time while holding the others constant. Started micrograd/value.py: built the Value class supporting .data, __repr__, + (__add__), and * (__mul__), plus got a head start on Day 3 by adding _prev and _op.- 

**Broke**
- i was stuck if nudging \(a\), \(b\), and \(c\) was meant to push \(d\) toward zero right away, and why d._prev only showed two items instead of all three inputs. realized we are only measuring sensitivity right now

**Learned**
- _prev tracks the immediate parent nodes of an expression (e.g., {-6.0, 10.0}), and _op records the final operation that combined them ('+'). Python translates a * b + c under the hood into (a.__mul__(b)).__add__(c)

**Tomorrow's first task**
- _prev tracks the immediate parent nodes of an expression (e.g., {-6.0, 10.0}), and _op records the final operation that combined them ('+'). Python translates a * b + c under the hood into (a.__mul__(b)).__add__(c)

## Day 3 (done Mon Dec 21)