```python
pip install pandas numpy matplotlib seaborn

```

    Defaulting to user installation because normal site-packages is not writeable
    Looking in links: /usr/share/pip-wheels
    Requirement already satisfied: pandas in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (2.0.3)
    Requirement already satisfied: numpy in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (1.24.3)
    Requirement already satisfied: matplotlib in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (3.7.2)
    Requirement already satisfied: seaborn in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (0.12.2)
    Requirement already satisfied: python-dateutil>=2.8.2 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from pandas) (2.8.2)
    Requirement already satisfied: pytz>=2020.1 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from pandas) (2023.3.post1)
    Requirement already satisfied: tzdata>=2022.1 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from pandas) (2023.3)
    Requirement already satisfied: contourpy>=1.0.1 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from matplotlib) (1.0.5)
    Requirement already satisfied: cycler>=0.10 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from matplotlib) (0.11.0)
    Requirement already satisfied: fonttools>=4.22.0 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from matplotlib) (4.25.0)
    Requirement already satisfied: kiwisolver>=1.0.1 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from matplotlib) (1.4.4)
    Requirement already satisfied: packaging>=20.0 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from matplotlib) (23.1)
    Requirement already satisfied: pillow>=6.2.0 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from matplotlib) (9.4.0)
    Requirement already satisfied: pyparsing<3.1,>=2.3.1 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from matplotlib) (3.0.9)
    Requirement already satisfied: six>=1.5 in /opt/conda/envs/anaconda-panel-2023.05-py310/lib/python3.11/site-packages (from python-dateutil>=2.8.2->pandas) (1.16.0)
    Note: you may need to restart the kernel to use updated packages.



```python
import pandas as pd
netflix_titles= pd.read_csv("netflix_titles.csv")
netflix_titles.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>show_id</th>
      <th>type</th>
      <th>title</th>
      <th>director</th>
      <th>cast</th>
      <th>country</th>
      <th>date_added</th>
      <th>release_year</th>
      <th>rating</th>
      <th>duration</th>
      <th>listed_in</th>
      <th>description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>s1</td>
      <td>Movie</td>
      <td>Dick Johnson Is Dead</td>
      <td>Kirsten Johnson</td>
      <td>NaN</td>
      <td>United States</td>
      <td>September 25, 2021</td>
      <td>2020</td>
      <td>PG-13</td>
      <td>90 min</td>
      <td>Documentaries</td>
      <td>As her father nears the end of his life, filmm...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>s2</td>
      <td>TV Show</td>
      <td>Blood &amp; Water</td>
      <td>NaN</td>
      <td>Ama Qamata, Khosi Ngema, Gail Mabalane, Thaban...</td>
      <td>South Africa</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>2 Seasons</td>
      <td>International TV Shows, TV Dramas, TV Mysteries</td>
      <td>After crossing paths at a party, a Cape Town t...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>s3</td>
      <td>TV Show</td>
      <td>Ganglands</td>
      <td>Julien Leclercq</td>
      <td>Sami Bouajila, Tracy Gotoas, Samuel Jouy, Nabi...</td>
      <td>NaN</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>1 Season</td>
      <td>Crime TV Shows, International TV Shows, TV Act...</td>
      <td>To protect his family from a powerful drug lor...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>s4</td>
      <td>TV Show</td>
      <td>Jailbirds New Orleans</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>1 Season</td>
      <td>Docuseries, Reality TV</td>
      <td>Feuds, flirtations and toilet talk go down amo...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>s5</td>
      <td>TV Show</td>
      <td>Kota Factory</td>
      <td>NaN</td>
      <td>Mayur More, Jitendra Kumar, Ranjan Raj, Alam K...</td>
      <td>India</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>2 Seasons</td>
      <td>International TV Shows, Romantic TV Shows, TV ...</td>
      <td>In a city of coaching centers known to train I...</td>
    </tr>
  </tbody>
</table>
</div>




```python
netflix_titles.info()
netflix_titles.shape
netflix_titles.columns
netflix_titles.describe()
```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 8807 entries, 0 to 8806
    Data columns (total 12 columns):
     #   Column        Non-Null Count  Dtype 
    ---  ------        --------------  ----- 
     0   show_id       8807 non-null   object
     1   type          8807 non-null   object
     2   title         8807 non-null   object
     3   director      6173 non-null   object
     4   cast          7982 non-null   object
     5   country       7976 non-null   object
     6   date_added    8797 non-null   object
     7   release_year  8807 non-null   int64 
     8   rating        8803 non-null   object
     9   duration      8804 non-null   object
     10  listed_in     8807 non-null   object
     11  description   8807 non-null   object
    dtypes: int64(1), object(11)
    memory usage: 825.8+ KB





<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>release_year</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>8807.000000</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>2014.180198</td>
    </tr>
    <tr>
      <th>std</th>
      <td>8.819312</td>
    </tr>
    <tr>
      <th>min</th>
      <td>1925.000000</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>2013.000000</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>2017.000000</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>2019.000000</td>
    </tr>
    <tr>
      <th>max</th>
      <td>2021.000000</td>
    </tr>
  </tbody>
</table>
</div>




```python
netflix_titles.dropna(inplace=True)
```


```python
netflix_titles.shape
```




    (5332, 12)




```python
netflix_titles.head(10)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>show_id</th>
      <th>type</th>
      <th>title</th>
      <th>director</th>
      <th>cast</th>
      <th>country</th>
      <th>date_added</th>
      <th>release_year</th>
      <th>rating</th>
      <th>duration</th>
      <th>listed_in</th>
      <th>description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>7</th>
      <td>s8</td>
      <td>Movie</td>
      <td>Sankofa</td>
      <td>Haile Gerima</td>
      <td>Kofi Ghanaba, Oyafunmike Ogunlano, Alexandra D...</td>
      <td>United States, Ghana, Burkina Faso, United Kin...</td>
      <td>September 24, 2021</td>
      <td>1993</td>
      <td>TV-MA</td>
      <td>125 min</td>
      <td>Dramas, Independent Movies, International Movies</td>
      <td>On a photo shoot in Ghana, an American model s...</td>
    </tr>
    <tr>
      <th>8</th>
      <td>s9</td>
      <td>TV Show</td>
      <td>The Great British Baking Show</td>
      <td>Andy Devonshire</td>
      <td>Mel Giedroyc, Sue Perkins, Mary Berry, Paul Ho...</td>
      <td>United Kingdom</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-14</td>
      <td>9 Seasons</td>
      <td>British TV Shows, Reality TV</td>
      <td>A talented batch of amateur bakers face off in...</td>
    </tr>
    <tr>
      <th>9</th>
      <td>s10</td>
      <td>Movie</td>
      <td>The Starling</td>
      <td>Theodore Melfi</td>
      <td>Melissa McCarthy, Chris O'Dowd, Kevin Kline, T...</td>
      <td>United States</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>PG-13</td>
      <td>104 min</td>
      <td>Comedies, Dramas</td>
      <td>A woman adjusting to life after a loss contend...</td>
    </tr>
    <tr>
      <th>12</th>
      <td>s13</td>
      <td>Movie</td>
      <td>Je Suis Karl</td>
      <td>Christian Schwochow</td>
      <td>Luna Wedler, Jannis Niewöhner, Milan Peschel, ...</td>
      <td>Germany, Czech Republic</td>
      <td>September 23, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>127 min</td>
      <td>Dramas, International Movies</td>
      <td>After most of her family is murdered in a terr...</td>
    </tr>
    <tr>
      <th>24</th>
      <td>s25</td>
      <td>Movie</td>
      <td>Jeans</td>
      <td>S. Shankar</td>
      <td>Prashanth, Aishwarya Rai Bachchan, Sri Lakshmi...</td>
      <td>India</td>
      <td>September 21, 2021</td>
      <td>1998</td>
      <td>TV-14</td>
      <td>166 min</td>
      <td>Comedies, International Movies, Romantic Movies</td>
      <td>When the father of the man she loves insists t...</td>
    </tr>
    <tr>
      <th>27</th>
      <td>s28</td>
      <td>Movie</td>
      <td>Grown Ups</td>
      <td>Dennis Dugan</td>
      <td>Adam Sandler, Kevin James, Chris Rock, David S...</td>
      <td>United States</td>
      <td>September 20, 2021</td>
      <td>2010</td>
      <td>PG-13</td>
      <td>103 min</td>
      <td>Comedies</td>
      <td>Mourning the loss of their beloved junior high...</td>
    </tr>
    <tr>
      <th>28</th>
      <td>s29</td>
      <td>Movie</td>
      <td>Dark Skies</td>
      <td>Scott Stewart</td>
      <td>Keri Russell, Josh Hamilton, J.K. Simmons, Dak...</td>
      <td>United States</td>
      <td>September 19, 2021</td>
      <td>2013</td>
      <td>PG-13</td>
      <td>97 min</td>
      <td>Horror Movies, Sci-Fi &amp; Fantasy</td>
      <td>A family’s idyllic suburban life shatters when...</td>
    </tr>
    <tr>
      <th>29</th>
      <td>s30</td>
      <td>Movie</td>
      <td>Paranoia</td>
      <td>Robert Luketic</td>
      <td>Liam Hemsworth, Gary Oldman, Amber Heard, Harr...</td>
      <td>United States, India, France</td>
      <td>September 19, 2021</td>
      <td>2013</td>
      <td>PG-13</td>
      <td>106 min</td>
      <td>Thrillers</td>
      <td>Blackmailed by his company's CEO, a low-level ...</td>
    </tr>
    <tr>
      <th>38</th>
      <td>s39</td>
      <td>Movie</td>
      <td>Birth of the Dragon</td>
      <td>George Nolfi</td>
      <td>Billy Magnussen, Ron Yuan, Qu Jingjing, Terry ...</td>
      <td>China, Canada, United States</td>
      <td>September 16, 2021</td>
      <td>2017</td>
      <td>PG-13</td>
      <td>96 min</td>
      <td>Action &amp; Adventure, Dramas</td>
      <td>A young Bruce Lee angers kung fu traditionalis...</td>
    </tr>
    <tr>
      <th>41</th>
      <td>s42</td>
      <td>Movie</td>
      <td>Jaws</td>
      <td>Steven Spielberg</td>
      <td>Roy Scheider, Robert Shaw, Richard Dreyfuss, L...</td>
      <td>United States</td>
      <td>September 16, 2021</td>
      <td>1975</td>
      <td>PG</td>
      <td>124 min</td>
      <td>Action &amp; Adventure, Classic Movies, Dramas</td>
      <td>When an insatiable great white shark terrorize...</td>
    </tr>
  </tbody>
</table>
</div>




```python
netflix_titles.rename(columns={'title':'Movie name'},inplace=True)

```


```python
netflix.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>show_id</th>
      <th>type</th>
      <th>Movie name</th>
      <th>director</th>
      <th>cast</th>
      <th>country</th>
      <th>date_added</th>
      <th>release_year</th>
      <th>rating</th>
      <th>duration</th>
      <th>listed_in</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>7</th>
      <td>s8</td>
      <td>Movie</td>
      <td>Sankofa</td>
      <td>Haile Gerima</td>
      <td>Kofi Ghanaba, Oyafunmike Ogunlano, Alexandra D...</td>
      <td>United States, Ghana, Burkina Faso, United Kin...</td>
      <td>September 24, 2021</td>
      <td>1993</td>
      <td>TV-MA</td>
      <td>125 min</td>
      <td>Dramas, Independent Movies, International Movies</td>
    </tr>
    <tr>
      <th>8</th>
      <td>s9</td>
      <td>TV Show</td>
      <td>The Great British Baking Show</td>
      <td>Andy Devonshire</td>
      <td>Mel Giedroyc, Sue Perkins, Mary Berry, Paul Ho...</td>
      <td>United Kingdom</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-14</td>
      <td>9 Seasons</td>
      <td>British TV Shows, Reality TV</td>
    </tr>
    <tr>
      <th>9</th>
      <td>s10</td>
      <td>Movie</td>
      <td>The Starling</td>
      <td>Theodore Melfi</td>
      <td>Melissa McCarthy, Chris O'Dowd, Kevin Kline, T...</td>
      <td>United States</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>PG-13</td>
      <td>104 min</td>
      <td>Comedies, Dramas</td>
    </tr>
    <tr>
      <th>12</th>
      <td>s13</td>
      <td>Movie</td>
      <td>Je Suis Karl</td>
      <td>Christian Schwochow</td>
      <td>Luna Wedler, Jannis Niewöhner, Milan Peschel, ...</td>
      <td>Germany, Czech Republic</td>
      <td>September 23, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>127 min</td>
      <td>Dramas, International Movies</td>
    </tr>
    <tr>
      <th>24</th>
      <td>s25</td>
      <td>Movie</td>
      <td>Jeans</td>
      <td>S. Shankar</td>
      <td>Prashanth, Aishwarya Rai Bachchan, Sri Lakshmi...</td>
      <td>India</td>
      <td>September 21, 2021</td>
      <td>1998</td>
      <td>TV-14</td>
      <td>166 min</td>
      <td>Comedies, International Movies, Romantic Movies</td>
    </tr>
  </tbody>
</table>
</div>




```python
netflix_titles.groupby('Movie name')['rating'].count().sort_values(ascending=True).head(10)
```




    Movie name
    #Alive                        1
    Rise of the Zombie            1
    Riphagen - The Untouchable    1
    Rip Tide                      1
    Ringan                        1
    Rim of the World              1
    Righteous Kill                1
    Right Here Right Now          1
    Rise: Ini Kalilah             1
    Riding Faith                  1
    Name: rating, dtype: int64




```python
netflix_titles['director'].value_counts().head(5)
```




    director
    Raúl Campos, Jan Suter    18
    Marcus Raboy              15
    Jay Karas                 14
    Cathy Garcia-Molina       13
    Martin Scorsese           12
    Name: count, dtype: int64




```python
netflix_titles['Movie name'].value_counts().head(5)
```




    Movie name
    Sankofa                             1
    Benji's Very Own Christmas Story    1
    Beneath the Leaves                  1
    Below Her Mouth                     1
    Being AP                            1
    Name: count, dtype: int64




```python
netflix_titles['country'].value_counts().sort_index(ascending=True)
```




    country
    , France, Algeria                                       1
    Argentina                                              35
    Argentina, Brazil, France, Poland, Germany, Denmark     1
    Argentina, Chile                                        2
    Argentina, Chile, Peru                                  1
                                                           ..
    Uruguay, Guatemala                                      1
    Uruguay, Spain, Mexico                                  1
    Venezuela                                               1
    Vietnam                                                 7
    Zimbabwe                                                1
    Name: count, Length: 604, dtype: int64




```python
import matplotlib.pyplot as plt
import seaborn as sns
```

    Matplotlib is building the font cache; this may take a moment.



```python
sns.countplot(x='type', data=netflix_titles)
plt.xticks(rotation = 45)
plt.title("Movies type")
plt.show()
```


    
![png](output_13_0.png)
    



```python
sns.lineplot(x='release_year', y='rating',data=netflix_titles)
plt.title("Ratings Per Year")
plt.show()
```


    
![png](output_14_0.png)
    



```python

```


```python

```
