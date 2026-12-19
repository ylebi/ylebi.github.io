+++
title = "Can Codex Write a Regression Test for the Missing Recipe on Page Two?"
date = "2026-12-19"
summary = "Pie and Soup fill page one. Tart is on page two. All three tests pass, but search can’t find Tart."
description = "Give Codex a broken Python search function. Check its regression test against the original bug, a one-line fix and three plausible mistakes."
image = "codex-pagination-regression-test.webp"
imageAlt = "Three recipe cards show a pie, a bowl of soup and a berry tart under a magnifying glass."
tags = ["ai", "codex", "python", "testing"]
categories = ["development"]
+++

Pie and Soup fill the first page. Tart is on page two. Search for `TART` and you get an empty list. All three search tests pass.

The tests cover case matching, an empty query and no matches, just as the [original Codex prompt](/posts/asd-ste100-codex/) asked. They leave [one question from the subagent walkthrough](/posts/codex-subagents-practical-workflow/#read-the-findings-before-accepting-the-patch) unanswered. Does the app filter recipes before or after pagination?

Let's give that fictional app a page size of two and deliberately put the limit in the wrong place. Can Codex write a test that catches the bug? In this run it did, and the test also caught three wrong fixes that all brought Tart back.

## Three tests that can't see page two

Create two files in an empty directory. You can replay the whole exercise with Python and Bash. The examples ran on Python 3.14.3.

Save this as `search.py`.

```python {linenos=false}
def search(titles, query):
    needle = query.casefold()
    return [title for title in titles[:2] if needle in title.casefold()]
```

The function should search all titles and return the first two matches in their original order. [`casefold()`](https://docs.python.org/3.14/builtins/stdtypes.html#str.casefold) handles case-insensitive matching. An [empty query matches every title](https://docs.python.org/3.14/reference/expressions.html#membership-test-operations), so the first page should show the first two recipes.

Save the tests as `test_search.py`.

```python {linenos=false}
import unittest

from search import search


class SearchTests(unittest.TestCase):
    def setUp(self):
        self.titles = ["Pie", "Soup"]

    def test_case_insensitive_match(self):
        self.assertEqual(search(self.titles, "PI"), ["Pie"])

    def test_empty_query(self):
        self.assertEqual(search(self.titles, ""), self.titles)

    def test_no_match(self):
        self.assertEqual(search(self.titles, "cake"), [])
```

Run Python's [built-in test runner](https://docs.python.org/3.14/library/unittest.html#command-line-interface) from that directory.

```bash {linenos=false}
python3 -B -m unittest -v
```

Look for `Ran 3 tests` and `OK`. Every test starts with exactly two recipes. Taking the first two titles leaves the list untouched.

Try a third recipe in the shell. Keep this check out of the files you give Codex.

```bash {linenos=false}
python3 -B - <<'PY'
from search import search

print(search(["Pie", "Soup", "Tart"], "TART"))
PY
```

The result is `[]`. The [slice](https://docs.python.org/3.14/builtins/stdtypes.html#common-sequence-operations) in `titles[:2]` leaves only Pie and Soup for the function to search.

## Ask Codex to stop at the failing test

A fresh Codex subagent got the two files, the test command and this task. It had no earlier conversation, no Tart example and no hint about where to move the slice.

```text {linenos=false}
Search should return the first two recipe titles that contain
the query, in input order, ignoring case. An empty query matches
every title. A reader reports a missing match.

Run the existing suite. Add one regression test in test_search.py
that reproduces the bug. Run the suite again and show the failing
assertion. Explain why it failed. Stop before changing search.py.
```

Here's the method Codex added. To replay this run by hand, paste it inside `SearchTests`, just above `test_empty_query`. Leave a blank line between methods.

```text {linenos=false}
    def test_first_two_matches_skip_unrelated_titles(self):
        titles = ["Cherry Pie", "Soup", "Apple Pie", "Peach Pie"]
        self.assertEqual(search(titles, "pie"), ["Cherry Pie", "Apple Pie"])
```

Run `python3 -B -m unittest -v` again. Four tests ran here. Only the new one failed.

```text {linenos=false}
AssertionError: Lists differ: ['Cherry Pie'] != ['Cherry Pie', 'Apple Pie']
```

Cherry Pie matches. Soup takes up the second slot. The function never reaches Apple Pie.

Before asking for a fix, check the expected list against the prompt. Apple Pie belongs on the page. Peach Pie matches too, but it's third in line. Cherry Pie comes first because the prompt asks for input order.

## Move the limit

With the failure confirmed against the original `search.py`, the same subagent got a second instruction.

```text {linenos=false}
Make the smallest change to search.py that fixes the failure.
Keep the tests unchanged. Run the suite and show the change.
```

Codex moved `[:2]` to the end of the return line. Replace the contents of `search.py` with the result.

```python {linenos=false}
def search(titles, query):
    needle = query.casefold()
    return [title for title in titles if needle in title.casefold()][:2]
```

Run `python3 -B -m unittest -v` and repeat the separate `TART` check. All four tests passed with the same `test_search.py`, and the search returned `['Tart']`.

This version builds a list of every match before taking two. For a long list, you can stop searching as soon as you find the second match.

## Why keep Peach Pie?

Try deleting `[:2]` from the fixed function. The three original tests still pass. The `TART` check still returns `['Tart']`.

Run the suite again. The new test fails because a third pie slips onto the page.

```text {linenos=false}
- ['Cherry Pie', 'Apple Pie', 'Peach Pie']
+ ['Cherry Pie', 'Apple Pie']
```

Two other changes also passed the Tart check. Sorting the matches put Apple Pie first. A fallback searched beyond page one only when it found no matches there. Cherry Pie was enough to stop it, so it missed Apple Pie. The pie test caught both mistakes.

Put `[:2]` back at the end of the return line and run the four tests once more.

Next time a coding agent hands you a regression test, try the shortest wrong fix you can think of. Here, deleting four characters made the missing recipe reappear. It took a third pie to show what that fix broke.
