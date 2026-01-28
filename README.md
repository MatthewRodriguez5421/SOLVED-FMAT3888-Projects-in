Download Link: https://assignmentchef.com/product/SOLVED-FMAT3888-Projects-in

<p></p>
<p>
	<a href="https://www.51zuoyejun.com/"><span><strong>FMAT3888 Projects in Financial Mathematics Semester 2, 2021</strong></span><br>
<span>Interdisciplinary Project:</span></a><span>&nbsp;Portfolio Optimisation with Market Data</span><br>
<span>Below we provide some questions for the interdisciplinary project. You may want to make some adjustment for</span><br>
<span>some parts of the questions, for example, but not limited to, adjusting the numbers in red or consider more</span><br>
<span>periods for the dynamic optimisation, in order to have more interesting results. In that case, please feel free to</span><br>
<span>do so.</span><br>
<span>Setup. In reality each asset class in the spreadsheet provided on canvas, e.g., Dev. Equities and Hedge Funds,</span><br>
<span>may contain several different assets. For the simplicity of analysis and presentation, without loss of generality</span><br>
<span>we assume each asset class behaves like a single asset and admits some price process. We will work on six asset</span><br>
<span>classes, including Cash (Asset Class 1), Dev. Equities (DEQ, Asset Class 2), Australian Equities (AEQ, Asset</span><br>
<span>Class 3), Emerging Market Equities (EMEQ, Asset Class 4) Australian Fixed Interest (AFI, Asset Class 5) and</span><br>
<span>Dev. Gov. Bonds (DGB, Asset Class 6).</span><br>
<span>Let Si = (Sit)t∈N be the price process for Asset Class i, i = 1, 2, 3, 4, 5, 6. Here time t is in months and thus</span><br>
<span>Sit is the price of Asset Class i at the end of the t-th month. For i = 1, 2, 3, 4, 5, 6, assume the dynamics of the</span><br>
<span>price of Asset Class i satisfies</span><br>
<span>Sit+1 = S</span><br>
<span>i</span><br>
<span>t · eX</span><br>
<span>i</span><br>
<span>t , t = 0, 1, 2, . . . . (1)</span><br>
<span>DenoteXt = (X</span><br>
<span>1</span><br>
<span>t , X</span><br>
<span>2</span><br>
<span>t , ..., X</span><br>
<span>6</span><br>
<span>t ). AssumeX0,X1,X2, . . . are i.i.d., and each admits multivariate normal distribution</span><br>
<span>with mean a = (a1, a2, ..., a6) ∈ R6 and covariance matrix B = (bij)i,j=1,2,3,4,5,6. For i = 1, 2, 3, 4, 5, 6, denote αit</span><br>
<span>the monthly return of Asset Class i in the t-th month. By (1),</span><br>
<span>αit =</span><br>
<span>Sit</span><br>
<span>Sit−1</span><br>
<span>− 1 = eXit − 1 =⇒ Xit = ln(1 + αit).</span><br>
<span>Note that the realised monthly returns αit for these asset classes since January 2001 to April 2021 are provided</span><br>
<span>in the spreadsheet.</span><br>
<span>1 Parameter Estimation</span><br>
<span>Q1. Estimate the parameters ai and bij for i, j = 1, 2, 3, 4, 5, 6 using market data for the two time intervals:</span><br>
<span>(A) from 1/1/2007 to 31/12/2010, (B) from 1/1/2011 to 31/12/2014.</span><br>
<span>Q2. For n = 1, 2, . . . , by (1) the return for Asset Class i from the beginning of the t-th month to the beginning</span><br>
<span>of the (t+ n)-th month is given by</span><br>
<span>αit,n =</span><br>
<span>Sit+n−1</span><br>
<span>Sit−1</span><br>
<span>− 1 = exp</span><br>
<span>(</span><br>
<span>t+n−1∑</span><br>
<span>k=t</span><br>
<span>Xik</span><br>
<span>)</span><br>
<span>− 1.</span><br>
<span>Show that</span><br>
<span>αit,n</span><br>
<span>d</span><br>
<span>= eY</span><br>
<span>i − 1, i = 1, 2, 3, 4, 5, 6 (2)</span><br>
<span>where (Y 1, Y 2, ..., Y 6) admits multivariate normal distribution with mean na and covariance matrix nB.</span><br>
<span>Q3. Let the random vector R(1) := (R</span><br>
<span>(1)</span><br>
<span>1 , R</span><br>
<span>(1)</span><br>
<span>2 , ..., R</span><br>
<span>(1)</span><br>
<span>6 ) (resp. R</span><br>
<span>(2) := (R</span><br>
<span>(2)</span><br>
<span>1 , R</span><br>
<span>(2)</span><br>
<span>2 , ..., R</span><br>
<span>(2)</span><br>
<span>6 )) model the joint</span><br>
<span>annual (resp. two-year) returns for six Asset Classes. For k = 1, 2 denote</span><br>
<span>µ</span><br>
<span>(k)</span><br>
<span>i := E</span><br>
<span>[</span><br>
<span>R</span><br>
<span>(k)</span><br>
<span>i</span><br>
<span>]</span><br>
<span>, c</span><br>
<span>(k)</span><br>
<span>ij := Cov</span><br>
<span>(</span><br>
<span>R</span><br>
<span>(k)</span><br>
<span>i , R</span><br>
<span>(k)</span><br>
<span>j</span><br>
<span>)</span><br>
<span>, ρ</span><br>
<span>(k)</span><br>
<span>ij :=</span><br>
<span>c</span><br>
<span>(k)</span><br>
<span>ij√</span><br>
<span>c</span><br>
<span>(k)</span><br>
<span>ii</span><br>
<span>√</span><br>
<span>c</span><br>
<span>(k)</span><br>
<span>jj</span><br>
<span>, i, j = 1, 2, 3, 4, 5, 6.</span><br>
<span>Use the results in Q1 and Q2 to compute/estimate µ</span><br>
<span>(k)</span><br>
<span>i , c</span><br>
<span>(k)</span><br>
<span>ij , ρ</span><br>
<span>(k)</span><br>
<span>ij for i, j = 1, 2, 3, 4, 5, 6 and k = 1, 2 for the two</span><br>
<span>time intervals (A) and (B) from Q1.</span><br>
<span>Remark: Here in the above we use lognormal distribution (instead of normal distribution) to model the annual</span><br>
<span>and two-year returns R(1) and R(2). See (2). The reason is that we would like the return rate to be above −1</span><br>
<span>(why?). For computational purpose, it might be easier to use normal distribution instead for R(1) and R(2) in</span><br>
<span>Q4 and Q6 later (if you use decide to use exponential utility). (Please check if that is the case or not.) You may</span><br>
<span>do so if that is the case.</span><br>
<span>Approximating lognormal by normal: Recall that ex− 1 ≈ x when x ≈ 0. Hence for Y ∼ N(µ, σ2), if Y ≈ 0</span><br>
<span>with large probability, i.e., when µ, σ2 ≈ 0 (why?), then with large probability eY − 1 ≈ Y and thus eY − 1 would</span><br>
<span>behaves like a normal random variable for the most of the time. In this case it is reasonable to approximate</span><br>
<span>eY − 1 by a normal random variable. One naive approach for the approximation is to use Y . However, as</span><br>
<span>E[eY − 1] ̸= E[Y ] and Var[eY − 1] ̸= Var[Y ], it may be better to do moment matching and to approximate using</span><br>
<span>normal distribution with mean E[eY − 1] and variance Var[eY − 1]. The same applies to the multivariate case.</span><br>
<span>2 Static Portfolio Optimisation</span><br>
<span>Q4. Consider an investor who statically invests all her wealth in these six asset classes for two years. Answer the</span><br>
<span>following questions for both cases where the estimation is based on two sets of market data, i.e., for time intervals</span><br>
<span>(A) and (B) from Q1.</span><br>
<span>(a) Solve the utility maximisation problem:</span><br>
<span>max E[U(R(2)w)]</span><br>
<span>subject to w1 + w2 + w3 + w4 + w5 + w6 = 1,</span><br>
<span>where w = (w1, w2, w3, w4, w5, w6)</span><br>
<span>T is the vector of weights, and U(x) = −e−γx with γ = 1.</span><br>
<span>(b) Comment on the differences of your results corresponding to the two data sets.</span><br>
<span>(c) Compare your result from (a) (with data set (B)) with the realised return on her portfolio using the market</span><br>
<span>data for the period from 1/1/2015 to 31/12/2016.</span><br>
<span>Q5. Under the setup of Q4, answer the following questions for both cases where the estimation is based on the</span><br>
<span>time intervals (A) and (B) from Q1.</span><br>
<span>(a) Find the efficient frontier for the market (Cash, DEG, AEQ, EMEQ, AFI, DGB) in the plane (σ, µ) using</span><br>
<span>the estimated parameters µi := µ</span><br>
<span>(2)</span><br>
<span>i , cij := c</span><br>
<span>(2)</span><br>
<span>ij , ρij := ρ</span><br>
<span>(2)</span><br>
<span>ij for i, j = 1, 2, 3, 4, 5, 6.</span><br>
<span>(b) Find the portfolio with the minimum variance which yields at least 12% for the expected return. To this</span><br>
<span>end, solve the optimisation problem:</span><br>
<span>min wTCw</span><br>
<span>subject to w1µ1 + w2µ2 + w3µ3 + w4µ4 + w5µ5 + w6µ6 ≥ 0.12,</span><br>
<span>w1 + w2 + w3 + w4 + w5 + w6 = 1,</span><br>
<span>where w = (w1, w2, w3, w4, w5, w6)</span><br>
<span>T is the vector of weights and C = [cij ] is the covariance matrix for R</span><br>
<span>(2).</span><br>
<span>2</span><br>
<span>(c) Comment on the differences of your results corresponding to the two data sets.</span><br>
<span>(d) Compare your result from (b) (with data set (B)) with the realised return on her portfolio using the market</span><br>
<span>data for the period from 1/1/2015 to 31/12/2016.</span><br>
<span>(e) Comment on the differences/similarities of your results from Q4 and Q5.</span><br>
<span>3 Dynamic Portfolio Optimisation</span><br>
<span>Q6. Consider an investor who invests all her wealth in these six asset classes for two years, during which she</span><br>
<span>will adjust her portfolio weights at the beginning of the second year. For k = 1, 2, denote ξk := (ξk1 , ξ</span><br>
<span>k</span><br>
<span>2 , ..., ξ</span><br>
<span>k</span><br>
<span>6 )</span><br>
<span>the returns of the six asset classes for the k-th year. Note that ξ1 and ξ2 are i.i.d. copies of R(1). Let w =</span><br>
<span>(w1, w2, ..., w6)</span><br>
<span>T (resp u = (u1, u2, ..., u6)</span><br>
<span>T ) be the portfolio weights at the beginning of the first year (resp.</span><br>
<span>second year). Then the return of the profolio over the two-year investment period is given by</span><br>
<span>G(w,u) = (1 + ξ1w)(1 + ξ2u)− 1. (why?)</span><br>
<span>Suppose the investor believes that parameters estimated using the data set (B) are valid. Assume short selling is</span><br>
<span>not allowed. Answer the following questions.</span><br>
<span>(a) Solve the utility maximisation problem:</span><br>
<span>max E[U(G(w,u))]</span><br>
<span>subject to w1 + w2 + ...+ w6 = 1, u1 + u2 + ...+ u6 = 1</span><br>
<span>where U(x) = −e−γx with γ = 1. Note u = u(ξ1) may depend on the realisation of ξ1.</span><br>
<span>(b) Compare your result with that for Q4(a).</span><br>
<span>Q7. Under the setup of Q6, answer the following questions.</span><br>
<span>(a) Solve the portfolio optimisation problem:</span><br>
<span>min Var[G(w,u)]</span><br>
<span>subject to E[G(w,u)] ≥ 0.12,</span><br>
<span>w1 + w2 + ...+ w6 = 1, u1 + u2 + ...+ u6 = 1.</span><br>
<span>Note here the control u = u(ξ1) may depend on the realisation of ξ1.</span><br>
<span>(b) Compare your result with that for Q5(b)</span><br>
<span>(b) Comment on the differences/similarities of your results from Q6 and Q7.</span><span></span>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com