The Logic Basically, a 3-bit sequence is a palindrome if the new bit coming in is the same as the one we saw two cycles ago.

I implemented this by storing the last two bits in a shift register. Every clock cycle, I compare the current input (x_i) against the oldest stored bit. If they match, the output goes high.

I also added a small 2-bit counter to handle the initial empty state. This ensures the system waits until it has received at least 3 bits of valid data before it starts asserting the output, preventing any "garbage" detections right after a reset.
