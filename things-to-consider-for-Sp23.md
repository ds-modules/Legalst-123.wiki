### Lab Problems
1. Lab 19 TF-IDF has a conceptual problem--the vectorization process is a model itself, and so the test-train split should happen before we model the data as a TF-IDF matrix, rather than modeling the whole data set and then splitting the data. I think we should include this as a "learning moment" but then have students do it in the proper order, i.e., divide the data and then vectorize it as TF-IDF.
2. Lab 19 should maybe also talk about logistic regression for classification. We discuss logit in Meeting 11.
3. Lab 2 (problems notebook) has a rogue cell that talks about an "incidents" dataframe that must be left over from the first version of the lab. This cell should be deleted.
4. Lab 3 question 1 on scatterplots--solution says that both response sets cluster toward zero, but it actually means they do strongly agree so take out the "not"
5. Lab 5 Central Limit Theorem -- we are not talking about liberal respondents, we are talking about all respondents' feeling thermometer scores for "liberals"

### Things to consider
1. We may want to change out datasets; instead of Old Bailey Online we could use CaseLaw dataset (but it is very different and not nearly as labeled); instead of SFPD incidents we may try another city; we could try once again for California trial court disposition dataset (if they are willing to share); how about a law & literature dataset?
2. we should refresh the problem sets to go along with the new data, which could be pretty radical if we go with CaseLaw or trial dispositions