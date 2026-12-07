One hot encoding: Use it when you have two variables that are not integer or float value. You make a matrix where each appearence is marked as one.

<img width="357" height="250" alt="Screenshot 2026-12-07 224135" src="https://github.com/user-attachments/assets/ff43b46b-ad45-472c-828f-c588c713e94b" />

Now you delete the first column. The absence of one in the other 2 variables tells that the first one was present.
We do not give 0,1,2 because the two gives it sense that 2 is more important than one.

<h2>Practical</h2>
Get dummies using Pandas:(not recommended as it does not remember the category you put it into)

<img width="1730" height="187" alt="image" src="https://github.com/user-attachments/assets/cd9bdc58-5167-4cdf-be9d-c5102bc0ae4e" />

Using scikit-learn:(better way, as it remembers what category you put variables into)
<img width="1782" height="547" alt="image" src="https://github.com/user-attachments/assets/a207f052-7d0a-423c-9c81-f3b20dc80bf3" />
