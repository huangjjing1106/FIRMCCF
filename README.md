# FIRMCCF
A vulnerability detection tool for custom cryptographic functions in Internet of Things (IoT) devices. 

# Details of FIRMCCF
Cryptographic techniques are widely used to safeguard software against privacy breaches. Efficiently detecting encryption algorithms in software to determine whether they meet security requirements is a critical task. However, traditional static and dynamic detection methods often suffer from high false alarm rates or low efficiency, as they cannot fully capture the structural and semantic features of cryptographic algorithms.

In this paper, we proposed FIRMCCF, a vulnerability detection tool for custom cryptographic functions in Internet of Things (IoT) devices. FIRMCCF leverages an improved deep learning encoder-decoder classification model, CodeT5-cate, to identify and classify cryptographic functions in source code and decompiled firmware. It then outputs highly structured meta-level attributes of cryptographic functions via a large language model (LLM) and detects vulnerabilities through a query-driven approach. 

# Data Set
We have made all experimental data and code publicly available for replication.
