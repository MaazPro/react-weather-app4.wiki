* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
```javascript
1 import React, { useState } from 'react';
2 const api = {
3  key: "a219b95eac21b3e02ace9179b96e8182",
4  base: "https://api.openweathermap.org/data/2.5/"
5 }
6
7 function App() {
8  const [query, setQuery] = useState('');
9  const [weather, setWeather] = useState({});
10
11  const search = evt => {
12    if (evt.key === "Enter") {
13      fetch(`${api.base}weather?q=${query}&units=metric&appid=${api.key}`)
14        .then(res => res.json())
15        .then(result => {
16          setWeather(result);
17          setQuery('');
18          console.log(result);
19        });
20    }
21  }
22
23  const dateBuilder = (d) => {
24    let months = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", 25"November", 26 "December"];
26   let days = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"];
27    let day = days[d.getDay()];
28    let date = d.getDate();
29    let month = months[d.getMonth()];
30    let year = d.getFullYear();
31
32    return `${day} ${date} ${month} ${year}`
33  }
34
35  return (
36    <div className={(typeof weather.main != "undefined") ? ((weather.main.temp > 16) ? 'app warm' : 'app') : 'app'}>
37      <main>
38        <div className="search-box">
39          <input 
40            type="text"
41            className="search-bar"
42            placeholder="Search..."
43            onChange={e => setQuery(e.target.value)}
44            value={query}
45            onKeyPress={search}
46          />
47        </div>
48        {(typeof weather.main != "undefined") ? (
49        <div>
50          <div className="location-box">
51            <div className="location">{weather.name}, {weather.sys.country}</div>
52            <div className="date">{dateBuilder(new Date())}</div>
53          </div>
54          <div className="weather-box">
55            <div className="temp">
56              {Math.round(weather.main.temp)}°c
57            </div>
58            <div className="weather">{weather.weather[0].main}</div>
59          </div>
60        </div>
61        ) : ('')}
62      </main>
63    </div>
64  );
65 }
66
67 export default App;
```