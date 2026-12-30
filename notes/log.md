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
- Estimated the derivative of f(x) = 3x^2 - 4x + 5 numerically (h = 0.000001) at x = 3, 2/3 and -3.
- Found the slopes of d = a*b + c by nudging a, b and c one at a time while holding the others still.
- Started micrograd/value.py: the Value class with data, `__repr__`, + and *. Got a head start on Day 3 by adding _prev and _op.

**Broke**
- I thought nudging a, b and c was supposed to push d toward zero right away, and I didn't get why d._prev showed only two items instead of all three inputs. Realized we're only measuring sensitivity for now.
- After deleting my a, b, c Value lines, d printed 4.000000999 instead of Value(data=4.0). The notebook was using old plain numbers left over from Part 2. Fix: Restart and Run All.

**Learned**
- _prev holds the two Values that were combined to make this one (e.g. -6.0 and 10.0), and _op is the operation that combined them ('+').
- Python turns `a * b + c` into `(a.__mul__(b)).__add__(c)` under the hood.

**Tomorrow's first task**
- Day 3: add f and L = d * f, then work out every gradient by hand with the chain rule.

## Day 3 

**Built**
- Built L = (a*b + c) * f and worked out all 7 gradients by hand with the chain rule.
- Wrote check(), which nudges one value by h = 0.001 and measures how much L changes. Every nudge matched my paper answers.
- Did a third expression on my own, L = (a + b) * c: gradients on paper first, then checked all 5 with check2().
- Added self.grad = 0.0 to the Value class and stored my hand gradients in .grad.

**Broke**
- Nudging e gave me 0. I had put e.data += h above e = a*b, so Python made a fresh e and erased the nudge. Fix: nudge after the value is created and before the next line uses it.
- Setting L.grad after calling check() didn't work.
- Wrote a += h instead of a.data += h. The nudge goes on the number, not the whole Value.

**Learned**
- child grad = parent grad × local slope. The parent is the box directly above, not always L.
- + passes the gradient straight through (local slope 1). * multiplies it by the other input.
- Values are calculated up the tree, gradients come back down.
- Nudging needs a full rerun for every value, so it's too slow for a big network. That's why backprop exists.

**Tomorrow's first task**
- Day 4: write _backward for + and *, so the code fills in the gradients instead of me.

