Welcome to the Merkle-tree-hardware-accelerator wiki!
With these VHDL files you can implement a hardware Merkle tree. You can make it the length you want depending on the required number of leaves. If your leave-number is not a power of 2 you can complete that with zeroes or any fixed leaves.
You can configure this number using several generics in Merkle_top.vhd. The bit-length of the words can be configured too.
To hash words the Keccak algorithm is used. It's an open-core project, one of its hardware implementations is redistributed there.