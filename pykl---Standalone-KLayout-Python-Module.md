The scope of this sub-project is to supply a standalone Python Module for the KLayout classes.

The current approach is an integrated interpreter: KLayout comes with a built-in Python interpreter. KLayout's classes in the "pya" module space are injected into that interpreter when starting the application. Python scripts *must* run in that environment when they want to use this extension.

The reasoning for this approach was the initial use case: Python (and Ruby) scripts were intended to extend and customize KLayout's functionality. 

Over time, many other applications emerged, many of them just using KLayout's algorithms without the user interface plus other libraries. The integrated interpreter approach means such applications need to run within KLayout. This limitation has received some criticism as it forces users into a certain infrastructure. In addition, the need to for integrating third-party components such as NumPy created a maintenance issue.

The solution to this problem is to supply a standalone Python module which can be used in third-party ecosystems such as PyCharm, Anaconda etc.

