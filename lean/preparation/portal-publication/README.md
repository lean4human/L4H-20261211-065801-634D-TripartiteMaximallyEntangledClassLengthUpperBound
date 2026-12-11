# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    An upper bound on coordinate length in the tripartite maximally entangled class

## Original statement

    For every triple of local dimensions at least three, does the maximally entangled class of Buniy, Feger and Kephart contain a tensor with at most the sum of the three dimensions minus two nonzero coordinates in a fixed product basis?
    
    $$
    \forall (d_1,d_2,d_3)\in\mathbb N^3,\quad
    \min(d_1,d_2,d_3)\ge 3
    \ \Longrightarrow\
    \exists v\in C_D,\quad L(v)\le d_1+d_2+d_3-2.
    $$
    
    This assertion is the existence direction of the shortest-length equality in the third clause of the authors’ conjecture.

## Source or original work

    Roman V. Buniy, Robert P. Feger and Thomas W. Kephart, Decoherence and the Classes of Maximally Entangled States, first arXiv version, 2022. Page eighteen, section three, subsection C, third clause of conjecture three point four, upper-bound implication. The definitions are in equation one, definition two point one, equation two and the paragraph defining the shortest length, and equations A one through A six with the following paragraph in appendix A.

## Definitions and assumptions

    For a triple $D=(d_1,d_2,d_3)$ of local dimensions, write $I_r=\{1,\dots,d_r\}$. Choose a basis of each factor of $\mathbb C^{d_1}\otimes\mathbb C^{d_2}\otimes\mathbb C^{d_3}$, and identify its tensor space $W_D$ with the space of complex arrays $v=(v_{ijk})$ in that product basis.
    
    The three linear contractions on vectors $x\in\mathbb C^{I_1}$, $y\in\mathbb C^{I_2}$ and $t\in\mathbb C^{I_3}$ are
    $$
    \begin{aligned}
    (F_1(v)x)_{jk}&=\sum_{i\in I_1}v_{ijk}x_i,\\
    (F_2(v)y)_{ik}&=\sum_{j\in I_2}v_{ijk}y_j,\\
    (F_3(v)t)_{ij}&=\sum_{k\in I_3}v_{ijk}t_k.
    \end{aligned}
    $$
    
    For $z\in W_D$, define the following three linear maps. All products in these contractions use the given complex entries without conjugation.
    $$
    \begin{aligned}
    (B_1(v)z)_{ab}&=\sum_{j\in I_2}\sum_{k\in I_3}v_{ajk}z_{bjk}
      &&(a,b\in I_1),\\
    (B_2(v)z)_{ab}&=\sum_{i\in I_1}\sum_{k\in I_3}v_{iak}z_{ibk}
      &&(a,b\in I_2),\\
    (B_3(v)z)_{ab}&=\sum_{i\in I_1}\sum_{j\in I_2}v_{ija}z_{ijb}
      &&(a,b\in I_3).
    \end{aligned}
    $$
    
    The four invariants are
    $$
    n_r(v)=\dim_{\mathbb C}\ker F_r(v)\quad(r=1,2,3),\qquad
    n_{123}(v)=\dim_{\mathbb C}\bigl(\ker B_1(v)\cap\ker B_2(v)\cap\ker B_3(v)\bigr).
    $$
    
    The class $C_D$ consists of the tensors that simultaneously attain the minimum of each of these invariants over all of $W_D$.
    $$
    v\in C_D\quad\Longleftrightarrow\quad
    \forall w\in W_D,\ \forall r\in\{1,2,3,123\},\ n_r(v)\le n_r(w).
    $$
    
    The coordinate length counts the nonzero entries in the chosen product basis.
    $$
    L(v)=\bigl|\{(i,j,k)\in I_1\times I_2\times I_3 : v_{ijk}\ne 0\}\bigr|.
    $$
