
## 1. Introduction
Blockchain technology has broad application prospects in many fields. How to improve the transaction processing performance is the major challenge currently encountered by the blockchain industry. Many projects including Ethereum have proposed various off-chain or on-chain processing capacity expansion technologies including transaction sharding, off-chain state channels, and etc. This article will focus on an on-chain expansion solution, Block-DAG, implemented on Darma Cash (DMCH) Project.  

## 2. The Problem
Traditional financial payment systems can process thousands to tens of thousands of transactions every second. By contrast, the transaction processing performance of Bitcoin differs by several orders of magnitude. The transaction processing performance of various well-known blockchain projects is shown in the table 2-1 below: 
  
![](https://cdn.discordapp.com/attachments/748213580637143052/748213972511227934/unknown.png)

### 2.1 Reasons for Low Performance
Bitcoin adopts the well-known chain structure to organize blocks, and the transactions that each block can contain are limited. When there are several miners working on a block, and several blocks are found at the same time, the miners need to select a "best chain" based on the longest chain principle and temporarily discard the other blocks. The reason why it is "temporary" is because the discarded block will continue to extend and meet the longest chain principle, and then take the place of the former best chain. At the top of the blockchain, the constant “selection, discarding, and convergence” process is called the "selection of the best chain".   

![](https://cdn.discordapp.com/attachments/748213580637143052/748214298441941022/unknown.png)

For example, there are 10 miners who have mined 10 blocks at the same level and at the same time, and in each block, there are 100 transactions, then only one block will be extended on the best chain, while the remaining 9 blocks will be discarded. Therefore, the 900 discarded transactions will be packaged and confirmed in the following blocks. So yes, if all of the 10 blocks can be confirmed at the same time, the processing performance will be increased by 10 times.  

Choosing the best chain will also bring another important security issue: 51% hash-rate attack. As mentioned earlier, miners who have control over hash-rate can actually manipulate the selection of the "best chain", and overwrite the previous block with their handpicked constructed blocks. So how to prevent 51% hash-rate attack and improve the security of the blockchain has become a hot topic in Bitcoin.  

## 3. Block-DAG Solution
Block-DAG uses a Directed Acyclic Graph (DAG) to organize blocks. DAG refers to a directed graph without loops. In a non-directed acyclic graph, if a line goes from point A to B via C, and then back to A, then a loop is formed. After changing the edge direction from “C to A” to “A to C”, it becomes a directed acyclic graph again. In other words, Block-DAG uses a "graph" instead of a "chain" to organize blocks, and thus fundamentally avoiding the performance and security issues of Bitcoin's "best chain selection". To put it simple, the difference between Block-DAG and traditional Bitcoin is "Bitcoin's block processing is single-core and single-threaded, while Block-DAG is multi-core and multi-threaded." (Figure 3-1).  

![](https://cdn.discordapp.com/attachments/748213580637143052/748215233763344434/unknown.png)

Blockchains that are based on Block-DAG are no longer a single chain structure. The entire block forms a network, as shown in the following figure:

![](https://cdn.discordapp.com/attachments/748213580637143052/748215332828741672/unknown.png)

As we all know, in a blockchain, blocks are constantly extended to a higher level. In Block-DAG, if a block does not have a new block linked to it, that means the block is at the "top" position, and such blocks are called "Tip". Starting from each Tip, genesis blocks can be traced through only one direction. Tip will be referenced by a new block, and a new block can reference several Tips at the same time. With the aid of the above figure, let's take a look at how the Block-DAG block extends itself:   

(1) At the very beginning, the entire blockchain has only one block – the “genesis block”, which means there is only 1 tip. Assuming that there’re 4 miners mining at the same time, 4 blocks {B, C, D, E} will be extended on the same tip.  

(2) Suppose that due to mining speed and network transmission, Miner A and Miner B have got {B, C}, Miner C has got {C, D, E}, and Miner D has only got {E} that he discovered all by himself. In this way, they continue to mine on the basis of Tip {B, C}, {C, D, E}, and {E}. They don't need to continue to wait until all node blocks to be consistent, or select the best chain from {B, C, D, E}.  

(3) Divide Tip {B, C, D, E} into three groups: {B, C}, {C, D, E}, {E}, which produces new blocks {F, H, I}, and the miners use them as Tip and continue to mine, and the rest can be done in the same way.  

In the Block-DAG block, after a tip is utilized by the next block, it is called the "father side", which is similar to the concept of the "father block" in Bitcoin. The "side" is the concept of the DAG algorithm, which will not be further elaborated here. As you can see, due to various unpredictable factors, not every Tip can be a "father side" and continue to extend. This kind of block will be discarded as an “orphan block” in DMCH.  

Besides, it is also worth noticing that when a new block appears, how many Tips are allowed to be referenced at best. Considering the most extreme case, if the new block is allowed to reference all the tips it can see, it means that there will be more parallel blocks at the same height, which will bring along the highest transaction processing performance, but the side effects are also very obvious. If there are enough miners, the block will expand without limit. Therefore, we should find a balance for the maximum number of Tips that can be referenced by new blocks. At present, the maximum number of tips that the DMCH allows new blocks to reference is 3. In Version 3 of DMCH, this value can be dynamically adjusted, and, after an integration with transaction shards, it will achieve a huge improvement in TPS.   


## 4. Block-DAG Sorting
Although it is not a must to sort Block-DAG blocks, in most application scenarios, sorting is very important. This is because in most cases, there is some sort of order-based correlation among transactions. The most typical case is “smart contracts”: the occurrence of a certain condition in one transaction is based on the final executive result of a certain condition in another transaction. Therefore, DMCH needs to "calculate" a "logical sequence" chain in the graphic block according to the algorithm.

 There are two purposes behind this:  

(1) To determine the sequence of transactions, so as to meet the business requirements in the upper level;  

(2) To discard orphan blocks; This logical sequence is very similar to the traditional Bitcoin chain structure, but there is also an essential difference between them: Bitcoin implements the sequence through the "Hash of the father block", while the "logical sequence" in DMCH is just a logical concept, and there are no physical connections between the blocks.  

The sorted set of blocks is called a "full order". Every block in a full order has only one increasing Topo Height. That is why you can see that there are two heights for each block at the same time on the block browser – Block Height and Topo Height, with the former one being the height of the block on the chain, and it always adds 1 to the Block Height of its largest Tip to ensure that the height of the chain will keep on increasing. Under the same Block-DAG, there may be blocks mined by several miners at the same time.  

With regard to the sorting of Block-DAG, many projects or teams have proposed their own solutions. These solutions have their own advantages and disadvantages. Let's see how DMCH is implemented:  

(1) After receiving the broadcast of a new block by the miner, the first step is to carry out validity check, using methods such as double-spending detection, transaction validity check, PoW verification, and PoS signature check, etc. Qualified block will be put into the block set.  

(2) According to the consensus algorithm, the starting point of the sorting will be found. Suppose “base” is the starting point, then “base” is the genesis block, which will be extended with the development of the blockchain. The block selected to be the “base” is a stable block (without any Side Block, which has been optimized in DMCHv2), and its order will not be changed for sorting in the “full order”.  

(3) Starting from “base”, all subsequent block transactions are temporarily marked as invalid.  

(4) Retrieve the latest set of tips, with the newly added block included, and the best block is selected as per the consensus algorithm, which is called “best”. DMCH has adopted the "cumulative difficulty sum" to determine the best tip selection. The so-called cumulative difficulty sum is the sum of the difficulty of all the blocks that passes from the genesis block to the current block.  

(5) Starting from “best”, tracing backwards to find its tip, and finally obtain all reachable blocks within the range of [“base”, “best”], and afterwards, sort them according to their cumulative difficulty, so as to get the final sorted block set. Obviously, the other tips in the set are not in the [“base”, “best”] range (as they are vertices, and there is no loop in the blocks), and they will be temporarily discarded. Even their father edge, if not referenced by another block, will be discarded at the same time. Temporary abandonment is the normal convergence process in Block-DAG, which will be further elaborated.  

(6) Transactions of all blocks in the range will be recalculated according to the sorted block order (Topo Height). Repeated transactions will be automatically marked as invalid. Therefore, double spending is spontaneously avoided, and all transactions have a sequence, which provides basic support for the operation of smart protocols. At the same height, the most difficult block is the main block, and the other blocks are called side blocks.  


![](https://cdn.discordapp.com/attachments/748213580637143052/748215568892690482/unknown.png)

As shown in Figure 4-1, the candidate tip set is {I, J, K}, and assuming that J is the “best” and A is “base”, the starting point (A has no Side Block), then all the Blocks {A,B,C,D,E,G,J} between [A, J] will be selected and sorted, and {F,I,H,K} will be temporarily discarded.
In the sorting of Block-DAG, there are two points worth noticing:  

(1) At the end of Block-DAG, there is always a set of blocks that waits to be converged and sorted. DMCH sets the minimum value of the chain height as 8, and keeps going forward until the starting point of the “base” is found. DMCHv3 is optimizing the algorithm to reduce the confirmation time. They are “unstable”, because the block may be discarded, and hence resulting in an unreliable transaction, which is very similar to unconfirmed blocks of Bitcoin. In DMCH, the current "stability height" can be obtained through the “getinfo” interface, that means stable and unstable blocks can be distinguished.  

(2) As for "temporary abandonment", suppose that the current chain has 10 candidate tips and only one block has been selected, then the remaining 9 blocks may not necessarily be discarded, or at least in most cases this will not happen. That is because the next new block will be selected according to the consensus algorithm when selecting the "father side" (up to 3 selections are allowed at the moment), so when the next new block is selected to be the “best”, they are naturally valid, as they belong to the reachable block in the [“base”, “best”] range. By analogy, the blocks continue to extend backwards, converge and be sorted, and most blocks will be considered valid. As in the above example, once a new block L is generated and {I, J, K} is referenced, all blocks prior to L will also be valid.  

 
![](https://cdn.discordapp.com/attachments/748213580637143052/748215707711438979/unknown.png)

## 5. Summary
Block-DAG is an excellent on-chain expansion solution, which effectively addresses the low processing capabilities in Bitcoin transactions. DMCH's Block-DAG technology is non-conflicting and effectively complementary to other off-chain capacity expansion solutions, such as Lightning Network. Combined with other capacity expansion technologies, DMCH's transaction processing capabilities will be further improved to a great extent. Meanwhile, DMCH's fast and simple block convergence sorting algorithm will also lay a solid foundation for the next smart contract application.  

We would like to thank Monroe for his outstanding contribution and exploration in anonymous technology. Based on Monroe’s anonymity framework, deployed Block-DAG, WASM smart contracts, and Layer 2 private SDWAN, Darma Cash will stand out from numerous anonymous blockchain projects and create a brand-new non-traditional blockchain ecosystem.





