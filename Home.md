Welcome to the insightface wiki!
## work of CS

The paper is basically about adding a loss function at the end.
In place of a standard softmax function, this paper proposes taking cos of log and then arccos of it. 
The resulted answer is then acted upon by softmax. 
The paper describes a further parameter that can be used. 

### Process:
1. For pose normalization, the paper uses another CNN. 
2. The paper uses ResNet100 and ResNet50. 
3. Remove the topmost layer, and add another layer. 
4. For error, the function uses a modification of softmax. 


#### Error function
In place of softmax function, use a series of a function. 
- Multiplicative angular margin penalty to enforce extra intra-class compactness and inter-class discrepancy simultaneously, leading to a better discriminative power of the trained model. 

> y =  arccos(cos(log())) 

> renormalize (y)

> apply softmax on the above-achieved data