# BoostBOLT - Retail Insights Dashboard with ML & Gemini AI

A comprehensive retail analytics dashboard featuring machine learning algorithms, AI-powered insights using Google's Gemini API, and stunning WebGL Galaxy backgrounds.

## 🚀 Features

### Machine Learning Analytics
- **Market Basket Analysis**: Apriori algorithm to discover product associations
- **Customer Segmentation**: K-Means clustering for customer behavior analysis
- **Interactive Visualizations**: Plotly charts and network graphs

### AI Integration
- **Gemini API**: Real-time business insights and recommendations
- **Smart Chat**: Ask questions about your retail data
- **Contextual Analysis**: AI understands your specific dataset

### Modern UI/UX
- **Galaxy Background**: Stunning WebGL star field animations with mouse interaction
- **Glassmorphism Design**: Beautiful translucent white interface elements
- **Interactive Effects**: ClickSpark animations and profile card tilt effects
- **Smooth Animations**: Dynamic KPI counters and transitions
- **Responsive Layout**: Works on desktop and mobile
- **CSV Upload**: Easy data import functionality with intelligent column mapping

## 📁 Project Structure

```
retail-dashboard-ml/
├── frontend/
│   ├── index.html          # Landing page
│   ├── dashboard.html      # Main dashboard
│   └── assets/
│       ├── style.css       # Glassmorphism styles
│       ├── script.js       # Main functionality
│       ├── charts.js       # ML visualizations
│       ├── galaxy.js       # WebGL Galaxy background
│       ├── galaxy.css      # Galaxy styling
│       ├── ogl.module.js   # WebGL framework
│       ├── profilecard.js  # Interactive profile cards
│       ├── profilecard.css # Profile card styling
│       ├── clickspark.js   # Click animation effects
│       └── csv-mapper.js   # Intelligent CSV processing
└── backend/
    ├── app.py              # Flask API server
    ├── model.py            # ML algorithms
    ├── requirements.txt    # Python dependencies
    ├── .env                # Environment variables
    └── data.csv           # Sample retail data
```

## 🛠️ Installation & Setup

### 1. Install Python Dependencies
```bash
cd backend
pip install -r requirements.txt
```

### 2. Set Gemini API Key (Optional)
The Gemini API key is already configured in the code. For production use, set it as an environment variable:
```bash
export GEMINI_API_KEY="your-api-key-here"
```

### 3. Run the Application
```bash
cd backend
python app.py
```

### 4. Access Dashboard
Open your browser and navigate to:
- Landing Page: `http://localhost:5000`
- Dashboard: `http://localhost:5000/dashboard.html`

## 📊 Dashboard Pages

### Overview
- **KPI Cards**: Total transactions, customers, revenue, products sold
- **Animated Counters**: Smooth number animations
- **CSV Upload**: Import your own retail data

### Basket Analysis
- **Association Rules**: Top product combinations with confidence scores
- **Network Graph**: Visual representation of product relationships
- **Recommendations**: AI-generated bundling suggestions

### Customer Segmentation
- **Cluster Visualization**: Interactive scatter plot of customer segments
- **Profile Cards**: Detailed cluster characteristics
- **Targeting Insights**: Marketing recommendations per segment

### AI Assistant
- **Gemini Chat**: Ask business questions about your data
- **Pre-built Queries**: Quick access to common insights
- **Real-time Analysis**: Get instant AI recommendations

### Developers Page
- **Team Profiles**: Interactive profile cards with tilt effects
- **Contact Integration**: Direct LinkedIn connections
- **Professional Showcase**: Meet the development team behind BoostBOLT

## 🤖 Sample AI Queries

Try asking these questions in the AI Assistant:

- "Which products should we bundle for discounts?"
- "How can we increase customer retention?"
- "What are the characteristics of our best customers?"
- "Which product categories drive the most revenue?"
- "How can we optimize our inventory based on purchase patterns?"

## 📈 Machine Learning Algorithms

### Apriori Algorithm
- **Purpose**: Market basket analysis
- **Output**: Frequent itemsets and association rules
- **Metrics**: Support, confidence, lift

### K-Means Clustering
- **Purpose**: Customer segmentation
- **Features**: Total spent, purchase frequency, average order value
- **Output**: Customer clusters with profiles

## 🔧 Customization

### Adjusting ML Parameters
- **Minimum Support**: Lower for more associations (default: 0.01)
- **Minimum Confidence**: Higher for stronger rules (default: 0.5)
- **Number of Clusters**: Adjust customer segments (default: 3)

### Adding Your Data
Upload a CSV file with these columns:
- `transaction_id`: Unique transaction identifier
- `customer_id`: Customer identifier
- `product`: Product name
- `quantity`: Number of items
- `price`: Item price
- `total_amount`: Transaction total
- `date`: Transaction date

## 🎨 Design Features

- **WebGL Galaxy Background**: Interactive star field with mouse repulsion effects
- **Glassmorphism**: Translucent white cards with backdrop blur
- **Smooth Animations**: CSS transitions, keyframes, and WebGL shaders
- **Color Palette**: Black space theme with white transparent elements
- **Typography**: Clean, modern font hierarchy
- **Icons**: Font Awesome integration
- **Interactive Effects**: ClickSpark animations and 3D profile card tilts

## 🛡️ Security Notes

- API key is included for demo purposes
- For production, use environment variables
- Implement proper authentication
- Validate all user inputs

## 📱 Browser Support

- Chrome 88+
- Firefox 87+
- Safari 14+
- Edge 88+

## 🚀 Next Steps

1. **Deploy to Cloud**: Use platforms like Heroku, Vercel, or AWS
2. **Add Authentication**: Implement user login/registration
3. **Database Integration**: Replace CSV with PostgreSQL/MongoDB
4. **Advanced ML**: Add forecasting and recommendation engines
5. **Real-time Updates**: WebSocket integration for live data

## 👥 Development Team

### MD AUJ KHAN
**Backend & ML Engineer**
- 🔧 **Expertise**: Flask API development, Machine Learning algorithms, Data processing
- 🤖 **Contributions**: Apriori algorithm implementation, K-Means clustering, Gemini AI integration
- 📧 **Contact**: [LinkedIn Profile](https://www.linkedin.com/in/auj-khan-b423b4198/)
- 🎯 **Role**: Lead backend developer responsible for ML model implementation and API architecture

### SUHAIB ASHRAF  
**Full Stack Developer**
- 🎨 **Expertise**: Frontend development, UI/UX design, WebGL animations
- ✨ **Contributions**: Galaxy background system, Interactive profile cards, Glassmorphism design
- 📧 **Contact**: [LinkedIn Profile](https://www.linkedin.com/in/suhaib-ashraf01/)
- 🎯 **Role**: Frontend architect responsible for modern UI components and visual effects

### Key Contributions
- **Collaborative Development**: Seamless integration between ML backend and interactive frontend
- **Modern Architecture**: Clean separation of concerns with RESTful API design
- **User Experience**: Focus on intuitive design with stunning visual effects
- **Performance Optimization**: Efficient algorithms and smooth animations
- **Code Quality**: Well-documented, maintainable codebase

---

## 🏆 Project Highlights

- ✅ **Production-Ready**: Comprehensive retail analytics solution
- ✅ **AI-Powered**: Advanced Gemini API integration for business insights
- ✅ **Modern UI**: Cutting-edge WebGL effects and glassmorphism design
- ✅ **Scalable Architecture**: Flask backend with modular frontend components
- ✅ **Data Flexibility**: Intelligent CSV processing for any retail dataset
- ✅ **Interactive Experience**: Mouse-responsive animations and 3D effects

---

**Built with**: Flask, Scikit-learn, Plotly, Gemini AI, WebGL, and modern web technologies.

**Developed by**: MD AUJ KHAN & SUHAIB ASHRAF
