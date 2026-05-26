# 🚍 Nagpur Bus Route Finder - Web Application

A full-stack web application using advanced DSA algorithms (Dijkstra, Prim's MST, KMP) to help users find bus routes in Nagpur city.

## 📋 Features

- **📍 Find Shortest Route (Dijkstra's Algorithm)**
  - Find the shortest distance between two bus stops
  - Display complete route with intermediate stops
  - Calculate estimated fare based on distance
  - Estimate travel time (24 km/h average speed)

- **🛣️ Minimum Spanning Tree (Prim's Algorithm)**
  - Generate optimal road network connecting all bus stops
  - Minimize total road cost
  - Display all edges in the MST

- **🔎 Bus Stop Search (KMP Algorithm)**
  - Search bus stops using pattern matching
  - Case-insensitive partial name matching
  - Find all matching stops efficiently

## 🛠️ Project Structure

```
BusRouteFinder/
├── backend/
│   ├── algorithms/
│   │   ├── Graph.js          (Bus network graph with 55+ stops)
│   │   ├── Dijkstra.js       (Shortest path algorithm)
│   │   ├── PrimMST.js        (Minimum spanning tree)
│   │   └── KMPSearch.js      (Pattern matching algorithm)
│   ├── package.json
│   └── server.js             (Express server with API endpoints)
├── frontend/
│   ├── index.html            (UI layout)
│   ├── styles.css            (Responsive styling)
│   └── app.js                (Client-side logic)
└── README.md
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm (comes with Node.js)

### Backend Setup

1. Navigate to the backend directory:
```bash
cd BusRouteFinder/backend
```

2. Install dependencies:
```bash
npm install
```

3. Start the server:
```bash
npm start
```

The server will run on `http://localhost:5000`

### Frontend Setup

The frontend is served by the Express server. Once the backend is running, open:
```
http://localhost:5000
```

in your web browser.

## 📡 API Endpoints

### GET /api/health
Check server status and available algorithms
```json
{
  "success": true,
  "message": "Nagpur Bus Route Finder API is running",
  "algorithms": ["Dijkstra", "Prim's MST", "KMP Search"],
  "stops_count": 55
}
```

### GET /api/stops
Get all available bus stops
```json
{
  "success": true,
  "stops": ["Sitabuldi", "Zero Mile", ...],
  "count": 55
}
```

### POST /api/dijkstra
Find shortest path between two stops
```json
Request:
{
  "source": "Sitabuldi",
  "destination": "Zero Mile"
}

Response:
{
  "success": true,
  "path": ["Sitabuldi", "Zero Mile"],
  "distance": 1,
  "fare": 12.00,
  "time": 3
}
```

### GET /api/prim-mst
Generate minimum spanning tree for all stops
```json
{
  "success": true,
  "mstEdges": [
    {"from": "Sitabuldi", "to": "Zero Mile", "cost": 1},
    ...
  ],
  "totalCost": 450,
  "edgesCount": 54
}
```

### POST /api/search-stops
Search stops by pattern using KMP algorithm
```json
Request:
{
  "query": "Nagpur"
}

Response:
{
  "success": true,
  "matches": ["Nagpur Railway Station", ...],
  "count": 8
}
```

## 🧮 Algorithms Explanation

### 1. Dijkstra's Shortest Path Algorithm
- **Time Complexity:** O((V + E) log V) using priority queue
- **Space Complexity:** O(V)
- **Use Case:** Find optimal route with minimum distance
- **Implementation:** Used with priority queue for efficient node selection

### 2. Prim's Minimum Spanning Tree
- **Time Complexity:** O((V + E) log V)
- **Space Complexity:** O(V + E)
- **Use Case:** Connect all bus stops with minimum total road distance
- **Implementation:** Greedy approach using priority queue

### 3. KMP (Knuth-Morris-Pratt) Search
- **Time Complexity:** O(n + m) where n is text length, m is pattern length
- **Space Complexity:** O(m) for LPS array
- **Use Case:** Efficient pattern matching for bus stop names
- **Implementation:** Uses Longest Prefix Suffix (LPS) array for optimization

## 🎨 Frontend Features

- **Responsive Design:** Works on desktop, tablet, and mobile
- **Tab Navigation:** Easy switching between features
- **Autocomplete:** Bus stop suggestions while typing
- **Real-time Results:** Instant API responses
- **Error Handling:** User-friendly error messages
- **Loading Indicator:** Visual feedback during processing
- **Fare Calculator:** Automatic fare calculation based on distance

## 📊 Bus Network Details

- **Total Bus Stops:** 55
- **Total Routes:** 70+
- **Average Distance:** ~5-10 km between stops
- **Coverage:** Entire Nagpur city

## 💰 Fare Structure

| Distance (km) | Fare (₹) |
|---------------|----------|
| ≤ 2          | 12       |
| ≤ 4          | 15       |
| ≤ 6          | 20       |
| ≤ 10         | 28       |
| ≤ 16         | 38       |
| ≤ 22         | 48       |
| > 22         | 50 + (distance-22) × 2 |

## 🧪 Testing

To test the APIs, you can use tools like:
- **Postman:** https://www.postman.com/
- **cURL:**
```bash
# Test Dijkstra
curl -X POST http://localhost:5000/api/dijkstra \
  -H "Content-Type: application/json" \
  -d '{"source":"Sitabuldi","destination":"Zero Mile"}'

# Test KMP Search
curl -X POST http://localhost:5000/api/search-stops \
  -H "Content-Type: application/json" \
  -d '{"query":"Nagpur"}'

# Test Prim's MST
curl http://localhost:5000/api/prim-mst

# Test Health
curl http://localhost:5000/api/health
```

## 📝 Browser Support

- Chrome (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)

## 🔧 Customization

### Add New Bus Stops
Edit `backend/algorithms/Graph.js` and add stops to the `createNagpurBusMap()` method:
```javascript
this.addStop("New Stop Name");
this.addRoute("Stop 1", "Stop 2", distance);
```

### Modify Fare Structure
Edit `backend/algorithms/Dijkstra.js` in the `calculateFare()` method

### Change Server Port
In `backend/server.js`, modify:
```javascript
const PORT = process.env.PORT || 5000; // Change 5000 to your port
```

## 🐛 Troubleshooting

**Port already in use:**
```bash
# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Mac/Linux
lsof -i :5000
kill -9 <PID>
```

**CORS Errors:**
Ensure the frontend URL matches the API base URL in `frontend/app.js`

**Module not found:**
```bash
cd backend
npm install
```

## 🚀 Deployment

### Deploy to Heroku
1. Create `Procfile` in backend:
```
web: node server.js
```

2. Deploy:
```bash
heroku create
git push heroku main
```

### Deploy to Vercel (Frontend only)
```bash
npm install -g vercel
cd frontend
vercel
```

## 📚 Java to JavaScript Conversion

This project converts the original Java bus route finder to a full-stack web application:

| Java | JavaScript |
|------|------------|
| `Graph_Bus.java` | `Graph.js` |
| `Dijkstra.java` | `Dijkstra.js` |
| `PrimMST.java` | `PrimMST.js` |
| `KMPTimeSearch.java` | `KMPSearch.js` |
| `Main.java` (CLI) | `server.js + app.js` (Web) |

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Created as an educational project demonstrating DSA algorithms in web development.

## 📞 Contact & Support

For issues, suggestions, or contributions, please create an issue or contact the development team.

---

**Happy traveling! 🚍✨**
