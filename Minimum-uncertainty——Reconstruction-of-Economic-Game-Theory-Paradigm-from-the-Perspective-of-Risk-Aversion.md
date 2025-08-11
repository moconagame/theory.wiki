Minimum uncertainty——Reconstruction of Economic Game Theory Paradigm from the Perspective of Risk Aversion
Yang
Abstract：This article attempts to establish a relatively simple model based on three basic assumptions by combining prospect theory and Nash equilibrium to reconcile the contradiction between bounded rationality in economic empirical experiments and mathematical optimization. This model is completely consistent with the conventional game theory model in specific cases, and describes a complex nonlinear decision-making interaction. On the basis of this model, it is possible to analyze more clearly the impact and value of different information on the decision-making of independent individuals.
Keyword：Rational choice，Nash equilibrium，Prospect Theory，loss aversion

1 Introduction
The rational person hypothesis, also known as rational choice theory, is a fundamental behavioral model in the study of economics and game theory. Its basic assumptions are completeness and transitivity. However, when this model is extended to non market situations, it is not smooth, such as social altruism.
As a result, scholars from various fields have developed models such as social preference theory, bounded rationality, prospect theory, and utility function to explain human behavior. However, such theories often take into account too many details of the social environment and add a large number of parameters to the model, making it difficult to mathematically calculate and generalize in multiple directions. Game theory and Nash equilibrium, on the other hand, can describe complex decision-making problems using simple mathematical matrices.
This article is based on the basic framework of game theory and Nash equilibrium, combined with the basic conclusions of prospect theory, and attempts to build a behavioral model with wider mathematical compatibility. This model is completely consistent with conventional game theory models in specific situations and describes a complex nonlinear decision-making interaction that can be used to mathematically describe non market situations.
2 Theoretical Basis
2.1 Prospect Theory
Prospect theory is an empirical study proposed by Professors Daniel Kahneman and Amos Tversky. This theory holds that human decision-making choices depend on the gap between the outcome and the outlook, rather than the outcome itself. The basic assumption is that: 1. Most people are risk averse when facing profits; 2. Most people are risk averse when facing losses; 3. Most people are more sensitive to losses than gains. This article refers to these three assumptions as risk aversion.
2.2 Nash equilibrium and Prisoner's Dilemma
Nash equilibrium is a concept of solution in game theory, which refers to a combination of strategies that satisfy the following property: any player who unilaterally changes their strategy in this combination (while keeping the strategies of other players unchanged) will not increase their own profits. At this point, each participant's strategy is the optimal response to the strategies of other participants. The prisoner's dilemma is a representative example of non zero sum games in game theory, used to describe the conflict between cooperation and betrayal that individuals may face in a game scenario, reflecting that the individual's best choice is not the group's best choice. Its basic form is presented as the following income matrix: 
<img width="339" height="91" alt="image" src="https://github.com/user-attachments/assets/89e42ad8-e157-4221-b951-6cc6f657b7d2" />

When both parties cooperate, they can each receive 3 benefits, while if one party betrays, they can receive 5 benefits and the other party will receive 0 benefits. If both parties betray each other, they will each receive 1 benefit.
3 Zeroing tendency assumption
From the above theories, it can be noted that there is a significant logical conflict between prospect theory and Nash equilibrium. The former believes that human behavior is based on reference point decision-making, while the latter assumes that people pursue optimal returns, and both have extremely high explanatory power in reality. This is often seen as an irreconcilable contradiction between social bounded rationality and economic complete rationality. It is believed that people face a complex and uncertain world, and often cannot make decisions through complete rationality.
However, in mathematical form, bounded rationality should clearly be a subset of complete rationality. In the state of quantitative pricing, any complex social behavior should be simplified into additive numbers in the model in order to make the model mathematically meaningful. There should be a mathematical inflection point between bounded rationality and complete rationality. 
Therefore, this article proposes the first hypothesis:
Any system will tend towards and maintain a combination of strategies that minimize its own losses.
Under this assumption, many systems will prioritize maintaining a zero profit balance while to some extent ignoring other potential gains and losses. Abbreviated as zeroing tendency.
For strategy return R and expected value E, there are：R-E=0；
The difference between the strategic return and the expected value is the surplus G：G=R-E=0；
The state where the difference between strategic returns and expected value is zero is called zero balance equilibrium.
This assumption first conforms to the loss sensitivity assumption of prospect theory, is also consistent with the profit risk aversion assumption, and conforms to the loss risk preference assumption when participants believe that risk can reduce losses; And this assumption is mathematically consistent with Nash equilibrium when the expected value E of participants is greater than the strategy return R and the surplus G is negative.
 
<img width="339" height="120" alt="image" src="https://github.com/user-attachments/assets/e42b8165-f629-4119-a02b-85d38c873c79" />

For the convenience of calculation and presentation, the payoff matrix of the prisoner's dilemma is first transformed into a single participant payoff matrix. The scenario can be translated as the benefit situation of different strategies for a participant in different external environments, resulting in the following single participant benefit matrix:
 
<img width="364" height="120" alt="image" src="https://github.com/user-attachments/assets/e7976b5a-c3ab-49dd-9a48-fe04cccc451e" />

Then add the expected value E, e ∈ (0,+∞) to the matrix to obtain the following expected value matrix:
 
<img width="351" height="120" alt="image" src="https://github.com/user-attachments/assets/af28ade8-4ee4-46b9-8092-36de759bd7bd" />

Simultaneously algebraize the expected value matrix, with strategy returns R={r1, r2,..., rn}, cooperative strategy returns (c1, c2), and betrayal strategy returns (b1, b2), to obtain the algebraic matrix: 
 
<img width="351" height="120" alt="image" src="https://github.com/user-attachments/assets/e6ef2b00-7690-4fd6-920f-6b4b4e45ea1f" />

At this point, there is no mathematical difference between the expected value matrix and the prisoner's dilemma, only an equal change, and the Nash equilibrium remains the same as before, where betrayal is strictly superior to cooperation. However, under the null hypothesis in this article, participants will prioritize the zero surplus equilibrium strategy that minimizes the difference between the strategy's returns and expected value to zero.
When the expected value e=0, participants do not prioritize betrayals with higher returns, but tend to adopt a cooperative strategy that maintains zero surplus equilibrium. As the expected value e increases, the zero balance strategy will form four stable zero balance equilibria corresponding to the four strategy returns (c1, c2, b1, b2) as the nodes of the return matrix change. These four situations represent the psychological processes of participants choosing the same strategy under different motivations.
At the same time, when the expected value e is at certain values, the difference between the cooperative strategy c and the betrayal strategy b and the expected value e is equal to the distance from the zero surplus：|c-e|=|b-e|。
At this point, there are three states: c>b, c<b, and c=b (where the case of c=b does not exist in the example matrix in this article and is logically consistent with the other two states), representing that the participants are in an unstable decision state. Both strategies comply with the loss minimization assumption and may switch from one strategy to another at any time. These three states can lead to two possible scenarios, where participants may shift from cooperation to betrayal, or from betrayal to cooperation.
Ultimately, four stable decision equilibria and two unstable decision equilibria were derived from the selection of two strategies, resulting in a total of six zero surplus decision equilibria.
For games with different numbers of strategies, the number of strategies n ∈ (0,+∞). By treating maintaining the status quo as a meta strategy, any game can obtain a basic strategy, which can be split into two strategies: agree and reject. Then, other strategies can be merged through probabilistic mathematical expectations to transform any game with different numbers of strategies into a basic game with two strategies.
Therefore, it can be considered that the six decision-making situations derived above have universal basis.
On the basis of the null hypothesis mentioned above, further consider the situation where the external environment chooses cooperation or betrayal. For the probability P of external environment strategy selection, the probability Pw of external environment cooperation selection, the strategy benefit R, the expected value E, e ∈ (0,+∞), there are: 
G=P·R-E=0
In the previous text, the strategic return R and expected value E are both fixed values, and according to the concept of utility in economics, they should be able to be merged into the same parameter. When adding the probability P of external environment strategy selection, it can be seen that the difference between strategy return R and expected value E is that the former is closely related to the external environment, while the latter mainly depends on the participants themselves
By sorting out the different situations of the probability Pw and expected value E of selecting cooperation in the external environment, calculating the decision-making situation of participants based on the null hypothesis, and recording the corresponding decisions of participants, it can be seen that:
As the probability Pw of external environment choosing cooperation increases and the expected value E increases, the participants' zeroing decisions will exhibit nonlinear changes at different nodes, presenting a special inverted triangle shape on the image. As the probability Pw of participants choosing to cooperate increases with the external environment, there may actually be a certain degree of betrayal in decision-making. This can to some extent describe the phenomenon of distrust among micro individuals in complex environments. As shown in the following figure: 
 
<img width="725" height="259" alt="image" src="https://github.com/user-attachments/assets/4bba088e-0bbb-406f-a926-6dbbd01052fe" />

And if the calculation process of the null hypothesis mentioned above is modified to the convergence of the comprehensive expectations of all benefits in different environments of the same strategy towards zero. Then another representation image can be obtained, in which participants will increase their probability of cooperation Pw with the external environment, normally increasing their probability of cooperation, and ultimately turning to betrayal under the influence of increasing expected value. As shown in the following figure: 
 
<img width="725" height="259" alt="image" src="https://github.com/user-attachments/assets/d3e34985-1602-4867-b383-505bd223ba2f" />

4 Limited assumption
It can be noted that there are two fundamental issues in the exploration of zero tendency mentioned above:
According to prospect theory and the loss minimization assumption in this article, participants may exhibit a counterintuitive decision to give up profits. Logically, losing strategic gains should be considered as losses, and abandoning strategic gains should not conform to the assumption of minimizing losses. And this decision to give up profits is based largely on ignoring external environmental strategy choices, without considering comprehensive expectations.
Secondly, when the distance between different strategies and zero surplus is equal, the null hypothesis cannot effectively provide decision-making predictions for participants.
Therefore, this article proposes a second hypothesis:
Any system that has not suffered losses will prioritize maintaining its original state rather than expanding its understanding of the strategy space and changing strategies.
Under this assumption, the system does not need to be fully aware of the strategy space of any game, and the decision to maintain the system largely depends on the initial environment and initial random selection. Abbreviated as finiteness.
In the following profit matrix, all profit scenarios are greater than or equal to 0, and participants may actually maintain any decision. 
 
<img width="351" height="91" alt="image" src="https://github.com/user-attachments/assets/29ffbb7f-8f0e-4a33-92a2-f26fe3f98695" />

The number of participant strategies is n, the number of external environment strategies is m, the strategy space composed of all strategies of each party is S=n × m, and the part of the strategy space known to the participants is s ∈ (0, S);
The cognitive level of different participants towards the strategy space is L=s/S, L ∈ (0,1).
The probability P of selecting external environmental strategies can be described by the frequency of events that occur in the external environment. The sum of all policy events occurring in the external environment is I, the frequency of cooperative strategy selection events occurring in the external environment is Iw, and the probability of cooperative strategy selection in the external environment is Pw. 
Pw=Iw/I
The total sum of strategy events in the external environment known to the participants is i, i ∈ (0, I), the frequency of cooperative strategy selection events in the external environment known to the participants is iw, the probability of cooperative strategy selection in the external environment known to the participants is Piw, and the cognitive level of the participants towards all external events is U. 
Piw=iw/i
U=i/I，U∈（0，1）
The rationality level of participants can be defined as f (s, i)=U · L. U · L=1 is equivalent to complete rationality.
Under the assumptions of zero tendency and finiteness, any system has the motivation to maintain a low level of rationality.
When the difference between the strategic returns of participants and their expected value is greater than or equal to zero, and the rationality level f (s, i) is low, the original strategy may experience losses in its unknown situation, leading to a decrease in the comprehensive expected returns to negative values. At this point, increasing the level of rationality means directly bearing this additional loss. Therefore, when the loss is too large and does not directly occur, participants will choose to ignore this new information and refuse to increase their level of rationality to maintain an ignorant and irrational state. 
5 Reflexivity assumption
The previous text derived the motivation for humans to maintain ignorance and irrationality from the assumption of limitations, but this does not conform to the technological development situation in real society.
Therefore, this article proposes a third hypothesis:
Any system will adjust its expectations of the outside world with corresponding periods and amplitudes when the loss is not zero, so that the final balance returns to zero.
Under this assumption, regardless of the initial decision and initial strategy profit surplus of the system, it will eventually tend towards zero surplus due to continuous changes in expected value.
When the system balance is zero, the random losses that may be caused by external natural environmental changes will make the balance negative, which will become the motivation for it to accept new information, expand its understanding of the strategy space, and improve its rationality. When the system suffers a loss balance of negative G<0, the system's adjustment time T and adjustment amplitude D for the expected value E, the original strategy return R and other strategy returns R ', the external environment strategy selection probability P, and the external remaining time Δ T determine whether the system chooses to adjust the strategy or adjust its own expected value: 
When G≠0，G=P·R-E+D/T·ΔT
When the adjustment time T is greater than the external remaining time Δ T, the system does not consider adjusting its own expected value. When the adjustment time T is less than or equal to the external remaining time Δ T, the system selects the option closest to zero balance between adjusting its own expected value and adjusting its strategy.
When T＞ΔT，f（R，R’）=min[（P·R-E）^2,（（1-P）·R’-E）^2]
When T≤ΔT，f（R，R’）=min[（P·R-E+D/T·ΔT）^2,（（1-P）·R’-E）^2]
It can be noted that due to the mutual relationship between the adjustment time T and adjustment amplitude D of the expected value E and the various nodes of the strategy returns R={r1, r2,..., rn}, participants may constantly change their strategies due to the disorderly and chaotic expected value, and may not reach a steady state equilibrium. As long as the participants have a very small adjustment time T and a very large adjustment amplitude D to independently change the expected value E, they can maintain the original strategy without making any changes forever. However, this means that the profit surplus of the original strategy is infinitely large, which is not in line with most practical situations and does not need to be discussed.
It can be assumed that when participants consider adjusting their strategies, it means that they are approaching the expected value E of the last known adjustment, and the expected value E is much greater than the ability to adjust within a specific time period. 
P·R-E+D/T·ΔT=（1-P）·R’-E
E≫D/T·ΔT
When simplifying calculations, the external remaining time Δ T can be set to 0, so there is no need to consider changes in the expected value E.
6 Summarize
In summary, under the three assumptions of Zero tendency, Limited, and Reflexivity in this article, the following functions can be constructed to predict the decision-making situations of different systems in different environments:
The cognitive level L of participants towards the strategy space, the cognitive level U of participants towards all external events, the probability Pi of participants choosing external environmental strategies, the strategy benefit R of participants, and the expected value E of participants.
Participants first make decisions based on their existing behavioral strategies and known strategy spaces, then determine their beliefs in the probability of external strategies based on their own understanding of the external environment, calculate the strategy benefits, and finally compare them with their expected benefits to choose the strategy that minimizes their own losses. 
f（L，U，P，R，E）=min[（Piw·r-e）^2]，r∈｛r1，r2，...，rn｝，r=L
In the previous discussion, this article established a relatively simple model based on three basic assumptions to reconcile the contradiction between economic empirical experiments and mathematical optimization, which can be referred to as zero surplus equilibrium. This model is completely consistent with the conventional game theory model in specific cases, and describes a complex nonlinear decision-making interaction.
The basic assumptions are as follows:
(1) Any system will tend to and maintain a combination of strategies that minimize its own losses.
(2) Any system that has not suffered losses will prioritize maintaining its original state rather than expanding its understanding of the strategy space and changing strategies.
(3) Any system will adjust its expectations of the outside world with corresponding periods and amplitudes when the loss is not zero, so that the final balance returns to zero.
Through the model established in this article, several basic inferences can be drawn:
(1) The mathematical turning point between bounded rationality and complete rationality occurs when the expected value equals the maximum strategic return. When the expected value exceeds the maximum benefit of all strategies, the decision-making behavior of participants will continuously approach that of fully rational individuals.
(2) There is no single incentive method that can consistently make most people choose specific strategies in the long run. In some cases, it may even result in completely opposite motivational outcomes.
(3) In areas that are difficult to quantify, behavior can still be predicted and calculated to a certain extent by comparing the original strategy with the new strategy. 
7 Discussion
The advantage of the model established in this article is that it is easier to fit into the existing market pricing situation in reality and can be used to infer an individual's internal pricing accordingly; At the same time, it is more convenient to handle situations where it is difficult to accurately quantify pricing, and has a higher applicability when facing social, psychological, physical, and short-term decision-making issues. On the basis of this model, it is possible to analyze more clearly the impact and value of different information on the decision-making of independent individuals. For this model, there is still room for further mathematical optimization and expansion, and it still needs to undergo practical empirical validity testing.
