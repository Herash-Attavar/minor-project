# minor-project

SpendDNA is basically "Spotify Wrapped," except instead of showing your top songs, it roasts where your money actually went.

You take 6 months of messy Indian bank/UPI transactions for a fictional Bengaluru engineer named Rahul Sharma and run them through Python to see:

The mess cleanup: Fixing four date formats, weird Rs./₹ strings, duplicate rows, and parent-company names (like BUNDL secretly being Swiggy).
The big picture: How much came in vs. went out—and spoiler, Rahul is burning through savings.
Your habits: Which categories and apps ate his wallet, what changed month to month, and whether he's ordering food at midnight.
Weird spikes: Transactions way bigger than normal for that category.
Vibe labels: Money archetypes like The Foodie, The Late-Night Snacker, or The Investor.

The catch is doing it old-school with Python, Pandas, and NumPy—no regex, no ML, no Counter, and no chart libraries like Matplotlib. Instead of image graphs, the final report prints straight to the screen with text bars and aligned columns so it's easy to screenshot.
