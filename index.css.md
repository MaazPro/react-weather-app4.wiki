```css
1 * {
2  margin: 0;
3  padding: 0;
4  box-sizing: border-box;
5 }
6
7 body {
8  font-family: 'Montserrat', sans-serif;
9 }
10
11 .app {
12  background-image: url('./assets/cold-bg.jpg');
13  background-size: cover;
14  background-position: bottom;
15  transition: 0.4 ease;
16 }
17
18 .app.warm {
19  background-image: url('./assets/warm-bg.jpg');
20 }
21
22 main {
23  min-height: 100vh;
24  background-image: linear-gradient(to bottom, rgba(0, 0, 0, 0.2), rgba(0, 0, 0, 0.75));
25  padding: 25px;
26 }
27
28 .search-box {
29  width: 100%;
30  margin: 0 0 75px;
31 }
32
33 .search-box .search-bar {
34  display: block;
35  width: 100%;
36  padding: 15px;
37
38  appearance: none;
39  background: none;
40  border: none;
41  outline: none;
42
43  background-color: rgba(255, 255, 255, 0.5);
44  border-radius: 0px 0px 16px 16px;
45  margin-top: -25px;
46
47  box-shadow: 0px 5px rgba(0, 0, 0, 0.2);
48  
49  color: #313131;
50  font-size: 20px;
51
52  transition: 0.4s ease;
53 }
54
55 .search-box .search-bar:focus {
56  background-color: rgba(255, 255, 255, 0.75);
57 }
58
59 .location-box .location {
60  color: #FFF;
61  font-size: 32px;
62  font-weight: 500;
63  text-align: center;
64  text-shadow: 3px 3px rgba(50, 50, 70, 0.5);
65 }
66
67 .location-box .date {
68  color: #FFF;
69  font-size: 20px;
70  font-weight: 300;
71  font-style: italic;
72  text-align: center;
73  text-shadow: 2px 2px rgba(50, 50, 70, 0.5);
74 }
75
76 .weather-box {
77  text-align: center;
78 }
79
80 .weather-box .temp {
81  position: relative;
82  display: inline-block;
83  margin: 30px auto;
84  background-color: rgba(255, 255, 255, 0.2);
85  border-radius: 16px;
86
87  padding: 15px 25px;
88
89  color: #FFF;
90  font-size: 102px;
91  font-weight: 900;
92
93  text-shadow: 3px 6px rgba(50, 50, 70, 0.5);
94  text-align: center;
95  box-shadow: 3px 6px rgba(0, 0, 0, 0.2);
96 }
97
98 .weather-box .weather {
99  color: #FFF;
100  font-size: 48px;
101  font-weight: 700;
102  text-shadow: 3px 3px rgba(50, 50, 70, 0.5);
103 }
```