# browser-train

Train a 345K-parameter GPT from scratch in one HTML file. No dependencies, no server, no build step. Opens in any browser including iPhone Safari.

**[Live demo](https://shayliv.github.io/browser-train/browser-train.html)**

One file. View source = the entire implementation. Autograd, attention, optimizer, tokenizer, training loop — all there.

## Run it

Download `browser-train.html`, open it. Or:

```
python3 -m http.server
# open localhost:8000/browser-train.html
```

Click "load shakespeare", click "train", watch it learn.

## What's in there

- Decoder-only transformer (3 layers, 4 heads, d_model=96)
- Tape-based reverse-mode autograd
- Fused causal self-attention (forward + backward in one function)
- AdamW with warmup + cosine decay
- Character-level tokenizer
- Multi-tab distributed training via BroadcastChannel
- ~47KB total
