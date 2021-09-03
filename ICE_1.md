#Lab1
## Code
`
import urllib.request
from bs4 import BeautifulSoup
import nltk
from nltk.corpus import stopwords
nltk.download('stopwords')

response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')
html = response.read()
soup = BeautifulSoup(html,"html5lib")
text = soup.get_text(strip=True)
tokens = [t for t in text.split()]
clean_tokens = tokens[:]
sr = stopwords.words('english')
for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)
freq = nltk.FreqDist(clean_tokens)
freq.plot(10, cumulative='False')

`

###website
[https://en.wikipedia.org/wiki/SpaceX]
(https://en.wikipedia.org/wiki/SpaceX)

###IMG output
![https://github.com/amiralitah/cse_nlp/blob/main/Screen%20Shot%202021-09-02%20at%205.05.37%20PM.png](https://github.com/amiralitah/cse_nlp/blob/main/Screen%20Shot%202021-09-02%20at%205.05.37%20PM.png)


1.   Why do we use stopwords? Why stopwords are not necessary for NLP frequency distribution.

**Answer:** Because in every text we faced low-level information such as "in, a, the, etc". Then, the plot would be useless or it would corrupt the result.

2.   Based on high-frequency words what information you can extract from the graph?

**Answer:** About this graph, we can understand this is about the website that I chose. For example, word "original" is counted 199 times or "SpaceX" is counted 355 times.

3.   Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?

**Answer:** Another frequency distribution can be Histogram. A histogram is distribution of numerical data. Numerical data is defined by nemburs and collected numbers. A histogram is an arithmetic operation. For example, it can added True and False answers in one page. Also, you can communicate the distribution of data quickly to others.