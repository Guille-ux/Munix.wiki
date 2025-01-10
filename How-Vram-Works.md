# How VRAM works

***

Vram is a virtual ram for Munix and Ansi-c (all systems works with it) to allow delete variants

***

## How Vram administrates de RAM 

- vram uses a long array of one type called Var, this type has a size of 64 bits one for char 6 chars for name and other char for is free or no
- Vram has a system to make vars, when you make a var, the var takes place in the first free slot of the Virtual Ram this solves the fragmentation memory but that is problem for arrays (in the future)
- Vram has also a system to delete vars only changing free from 0 to 1