# semantic-restaurant-menu
semantic-restaurant-menu
# Pure HTML Restaurant Menu

## Project Overview
This is a restaurant menu built purely with **HTML5**. The main goal of this project was to practice semantic structure and properly utilize all three types of HTML lists:
- `<ol>` (Ordered Lists)
- `<ul>` (Unordered Lists)
- `<dl>` (Description Lists)

I'm pretty happy with how it turned out, but I'm always looking to improve! If you see any bugs or have suggestions for better semantic practice, **feedback is more than welcome!**

---

## Developer's Journal & Lessons Learned

> *"This was my first slightly complex HTML project, and it taught me a valuable lesson about patience and attention to detail."*

### The 30-Minute Bug
During development, I got stuck on a bug that took me about 30 minutes to resolve. I accidentally wrote `<dl>` instead of `<dt>` in my description list. 

This caused a domino effect:
1. The `<dd>` tag was no longer properly structured as a child element.
2. The definition term (`<dt>`) was completely missing from the markup.

To make things harder to fix, I had **copy-pasted this mistake 4 times** and added content to each block before noticing the structure was broken!

### Key Takeaway
My biggest mistake wasn't the syntax error itself—it was **unnecessarily rushing** to finish the project quickly. Moving too fast caused me to duplicate bugs that took longer to clean up later. 

**Lesson learned:** Slow down, validate early, and double-check the core structure before duplicating code!
