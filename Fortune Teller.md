# Fortune Teller

## The Challenge
> Our security team built a "cryptographically secure" random number generator. The lead engineer assured us it was basically AES. He has since been let go.  
> — Garv (@GarvK07)

We are given the first four outputs of a Linear Congruential Generator (LCG) and a ciphertext:

- output_1 = 4176616824  
- output_2 = 2681459949  
- output_3 = 1541137174  
- output_4 = 3272915523  
- ciphertext = 3cff226828ec3f743bb820352aff1b7021b81b623cff31767ad428672ef6

The generator follows:

$$x_{n+1} \equiv (a \cdot x_n + c) \pmod m$$

Where:
- $m = 2^{32} = 4294967296$  
- $a$, $c$ are unknown  

The flag is encrypted by XORing it with the 5th output.

---

## Key Idea

We form equations based on the generator's state:

$$x_2 \equiv a \cdot x_1 + c \pmod m$$
$$x_3 \equiv a \cdot x_2 + c \pmod m$$

Subtracting the two equations eliminates $c$:

$$x_3 - x_2 \equiv a \cdot (x_2 - x_1) \pmod m$$

Solving for $a$ using the modular inverse:

$$a \equiv (x_3 - x_2) \cdot (x_2 - x_1)^{-1} \pmod m$$

Once we have $a$, we can easily find $c$:

$$c \equiv x_2 - a \cdot x_1 \pmod m$$

---

## Procedure

### Step 1: Find the multiplier ($a$)
To find $a$, we calculate the modular inverse of $(x_2 - x_1)$. I used a dedicated Python script for this since Python's built-in `pow()` function handles modular inverses easily:

```python
m = 2**32
x1 = 4176616824
x2 = 2681459949
x3 = 1541137174

# Calculate 'a' using modular inverse

x32 = (x3 - x2) % m
x21 = (x2 - x1) % m
a = (x32 * pow(x21, -1, m)) % m

#The value of a is 3355924837
```

### Step 2: Find the increment ($c$)
Once $a$ was found, I used a second Python script to solve for $c$ by rearranging our initial equation to $c \equiv x_2 - a \cdot x_1 \pmod m$:

```python
m = 2**32
x1 = 4176616824
x2 = 2681459949

# Use the value of a calculated above

a = 3355924837
c = (x2 - a * x1) % m

#The value of c is 2915531925

```

### Step 3: Verify the 4th output ($x_4$)
Before predicting the XOR key, it is important to verify that our derived $a$ and $c$ values are correct. We can do this by checking if calculating the next state from $x_3$ gives us the known $x_4$:

$$(a \cdot x_3 + c) \pmod m == x_4$$

Calculating this confirms our parameters are perfectly aligned with the challenge.

### Step 4: Predict the 5th output ($x_5$)
With our verified $a$ and $c$, I used another quick Python script to predict the 5th output, which acts as our XOR key for the ciphertext:

```python
m = 2**32
x4 = 3272915523

# Paste the values from previous steps

a = 3355924837
c = 2915531925
x5 = (a * x4 + c) % m

#The value of x5 comes out to be 1233863684
```

### Step 5: Decrypt the Flag
1. Convert x5 to hexadecimal.
2. Take 2 hexadecimal digits at a time and xor it with 2 digits of the ciphertext. Once the hexadecimal equivalent of x5 is over, again repeat it. x5 is a repeating unit.
3. Convert the final hexadecimal value (obtained after xor) to ASCII.
4. The ASCII gives the flag.

---

## Flag
utflag{pr3d1ct_th3_futur3_lcg}