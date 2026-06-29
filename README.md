# sha256
Youre right to ask about direct counting. Let me clarify how I actually count hashes.
I dont estimate from throughput. Each GPU thread increments a 64-bit atomic counter before computing the hash. This counter is stored in GPU memory and read back to the host only when I check progress (every ~100 batches). Theres no per-hash CPU communication.
About the overhead concern: I dont treat "high-scoring" hashes differently. For every hash, I compute the same scoring function (CLZ sum across three words) and write results to a buffer if score >= 30. Theres no special handling for 32-bit matches or any other threshold that would slow things down. The atomic increment happens for all hashes equally.
Total count: 4.59 trillion hashes (verified by summing counter values across all kernel runs).
The best hit was 54 bits out of 96:

Message: 32a8571b879de4d2947fe3183083d46cf11926190f071831010a3e728ba5a147

SHA-256: 95f619748cbdba21c637644613c6b2802b1bb7443cba88b500000020ac343774

H0 = 95f61974 (target 95f61999) → 24 leading bits match
H6 = 00000020 (target 00000000) → 26 leading bits match  
H7 = ac343774 (target a41f32e7) → 4 leading bits match
Also found 50/96 at 822.5B hashes and 49/96 at 1.77T hashes.
Scoring method: for each hash, take H0, H6, H7 (three 32-bit words from the 8-word SHA-256 output), XOR with targets, count leading zeros, sum. Max possible is 96.
Message generation: deterministic PRNG (splitmix64) with structured vectors XORed into message words. I can share the vectors if you want to replicate.
Now about "somebody would have noticed": I think the key is that Im not testing SHA-256 in general. Im testing a specific combination of (1) structured input patterns and (2) a specific scoring function. If someone did a standard preimage search or collision search, they wouldnt see this because theyre looking for different things. The bias (if real) might only appear with this particular setup.
Statistical significance: for a random search, expected work for 54 bits is 2^54 ≈ 18 quadrillion hashes. I found it at 2T. The exact probability is hard to calculate because score=54 can be achieved multiple ways (24+26+4, 32+18+4, 20+20+14, etc.), but even with union bound over all combinations, finding this at 2T hashes seems unlikely. Id estimate p < 0.001, but Im not confident – if you have a better way to compute this, please share.
Im not claiming SHA-256 is broken. Im documenting an observation and asking for help understanding it. If I made an error in counting or scoring, please point it out. If its real, I want to know why.
Verification: hash the message bytes and check you get the same output.


