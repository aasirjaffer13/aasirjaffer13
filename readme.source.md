# Aasir Jaffer Lone

```aura width=860 height=200 link="https://collectioneur.github.io/readme-aura/"
<div style={{
  width: '100%', height: '100%', background: '#080b14',
  display: 'flex', alignItems: 'center', fontFamily: 'Inter',
  position: 'relative', overflow: 'hidden', borderRadius: 16,
  border: '1px solid rgba(70,120,255,0.24)'
}}>
  <style>{`
    @keyframes drift-a {
      0%, 100% { transform: translate(0px, 0px); opacity: .75; }
      50% { transform: translate(210px, -18px); opacity: 1; }
    }
    @keyframes drift-b {
      0%, 100% { transform: translate(0px, 0px); opacity: .55; }
      50% { transform: translate(-170px, 15px); opacity: .9; }
    }
    @keyframes pulse {
      0%, 100% { opacity: .45; transform: scale(1); }
      50% { opacity: .9; transform: scale(1.18); }
    }
    #aura-glow-a { animation: drift-a 12s ease-in-out infinite; }
    #aura-glow-b { animation: drift-b 15s ease-in-out infinite; }
    #aura-glow-c { animation: pulse 8s ease-in-out infinite; }
  `}</style>

  <svg width="860" height="200" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="aura-blue">
        <stop offset="0%" stopColor="rgba(30,110,255,.58)" />
        <stop offset="100%" stopColor="rgba(30,110,255,0)" />
      </radialGradient>
      <radialGradient id="aura-violet">
        <stop offset="0%" stopColor="rgba(130,65,255,.52)" />
        <stop offset="100%" stopColor="rgba(130,65,255,0)" />
      </radialGradient>
      <radialGradient id="aura-cyan">
        <stop offset="0%" stopColor="rgba(0,205,220,.32)" />
        <stop offset="100%" stopColor="rgba(0,205,220,0)" />
      </radialGradient>
    </defs>
    <ellipse id="aura-glow-a" cx="230" cy="205" rx="270" ry="175" fill="url(#aura-blue)" />
    <ellipse id="aura-glow-b" cx="650" cy="205" rx="250" ry="170" fill="url(#aura-violet)" />
    <ellipse id="aura-glow-c" cx="470" cy="180" rx="210" ry="130" fill="url(#aura-cyan)" />
  </svg>

  <div style={{
    position: 'absolute', left: 42, top: 51, width: 98, height: 98,
    borderRadius: 50, padding: 3,
    background: 'linear-gradient(135deg, #438bff, #9a55ff)',
    display: 'flex', alignItems: 'center', justifyContent: 'center'
  }}>
    <img src={github?.user?.avatarUrl ?? 'https://github.com/aasirjaffer13.png'}
      width={92} height={92} style={{ borderRadius: 46 }} />
  </div>

  <div style={{
    display: 'flex', flexDirection: 'column', marginLeft: 166,
    gap: 9, position: 'relative'
  }}>
    <div style={{
      display: 'flex', fontSize: 35, fontWeight: 800,
      color: '#f5f7ff', letterSpacing: '-1.1px', lineHeight: 1.05
    }}>
      {github?.user?.name || 'Aasir Jaffer Lone'}
    </div>
    <div style={{
      display: 'flex', fontSize: 14, color: '#b8c7e8',
      fontWeight: 500, letterSpacing: '.15px'
    }}>
      B.Tech CSE (AI/ML) · VIT Bhopal · Machine Learning & Software
    </div>
    <div style={{ display: 'flex', gap: 8, marginTop: 4, flexWrap: 'wrap' }}>
      {['Python', 'Machine Learning', 'Deep Learning', 'Computer Vision'].map(function(tag, i) {
        return <div key={tag} style={{
          display: 'flex', padding: '5px 10px', borderRadius: 18,
          background: 'rgba(55,105,220,.16)',
          border: '1px solid rgba(105,145,255,.3)',
          color: '#d5e2ff', fontSize: 11, fontWeight: 600
        }}>{tag}</div>;
      })}
    </div>
  </div>
</div>
```

<p align="center">
  <a href="https://github.com/aasirjaffer13">GitHub</a> ·
  <a href="https://www.linkedin.com/in/aasir-jaffer-88a826366/">LinkedIn</a> ·
  <a href="https://aasir-jaffer-portfolio.vercel.app">Portfolio</a> ·
  <a href="mailto:aasirjaffer15@gmail.com">Email</a>
</p>

## About

I'm a second-year B.Tech Computer Science student at **VIT Bhopal**, specialising in **Artificial Intelligence and Machine Learning**.

I enjoy understanding how intelligent systems work, experimenting with machine learning models, and building software around practical problems. My current interests include computer vision, OCR, natural language processing, and applied AI research.

I value strong fundamentals, careful experimentation, and learning by building.

## What I'm Working On

- **Machine Learning:** model development, evaluation, feature engineering, and experimentation.
- **Computer Vision & OCR:** exploring text recognition workflows, including work with Kashmiri-script data.
- **NLP & Language Technology:** learning text processing, semantic search, embeddings, and language-focused applications.
- **Software Engineering:** strengthening Java, C/C++, Python, DSA, databases, and development workflows.

## Featured Projects

### Kashmiri OCR
Experimenting with an OCR pipeline for Kashmiri-script text recognition, including dataset preparation, vocabulary expansion, model training, and evaluation. This work is part of my broader interest in language technology and digital preservation.

**Focus:** OCR · Computer Vision · Deep Learning · Dataset Engineering

### Adab for Kasheer
A digital-literature initiative focused on preserving and making Kashmiri literary heritage more accessible. The project explores an archive experience with language-support features.

**Focus:** Kashmiri Literature · Vite · Supabase · Digital Preservation  
**Status:** In development · [Repository](https://github.com/aasirjaffer13/Adab-For-Kashaer)

### YechuFraud
A machine-learning project exploring fraud detection and security-focused analytics. The goal is to build a complete workflow from data exploration and model evaluation to a usable application.

**Focus:** Machine Learning · Fraud Detection · Data Analysis  
**Status:** In progress

### Heart Disease Prediction
A machine-learning classification project exploring the use of health-related features to predict heart-disease risk. Built as a practical exercise in preprocessing, model training, and evaluation.

**Focus:** Classification · Scikit-learn · Model Evaluation

### Real Estate Price Prediction
A regression project focused on estimating property prices from structured features, with emphasis on data preparation, feature relationships, and model evaluation.

**Focus:** Regression · Pandas · Scikit-learn

## Technologies

**Languages**

`Python` `Java` `C` `C++` `JavaScript` `SQL`

**AI / Machine Learning**

`Scikit-learn` `PyTorch` `TensorFlow` `NumPy` `Pandas` `Matplotlib` `Jupyter`

**Areas of Interest**

`Machine Learning` `Deep Learning` `Computer Vision` `OCR` `NLP` `Semantic Search`

**Web & Data**

`HTML` `CSS` `React` `Vite` `Flask` `Django` `Supabase` `MySQL` `PostgreSQL`

**Tools**

`Git` `GitHub` `VS Code` `Google Colab` `Linux` `Docker` `Vercel`

*This list reflects tools and areas I have used, studied, or am actively exploring; proficiency varies by technology.*

## Currently Learning

- Data Structures and Algorithms with Java
- Deep learning foundations and model evaluation
- Natural language processing and retrieval-based systems
- Computer vision and OCR pipelines
- Software design, databases, and deployment practices

## GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=aasirjaffer13&show_icons=true&hide_border=true&bg_color=080b14&title_color=79a7ff&text_color=c7d3e8&icon_color=9b7bff&rank_icon=github" height="165" alt="GitHub statistics" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=aasirjaffer13&layout=compact&hide_border=true&bg_color=080b14&title_color=79a7ff&text_color=c7d3e8" height="165" alt="Most used repository languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=aasirjaffer13&hide_border=true&background=080b14&ring=79a7ff&fire=9b7bff&currStreakLabel=c7d3e8&sideLabels=c7d3e8&dates=8290aa" height="165" alt="GitHub contribution streak" />
</p>

## Connect

I'm always interested in thoughtful conversations around AI, machine learning, computer vision, language technology, and collaborative projects.

- **Portfolio:** https://aasir-jaffer-portfolio.vercel.app
- **LinkedIn:** https://www.linkedin.com/in/aasir-jaffer-88a826366/
- **Email:** aasirjaffer15@gmail.com

```aura width=860 height=28 link="https://collectioneur.github.io/readme-aura/"
<div style={{
  width: '100%', height: '100%', display: 'flex',
  justifyContent: 'center', alignItems: 'center',
  background: '#080b14', borderRadius: 8
}}>
  <span style={{
    fontSize: 11, color: 'rgba(155,175,215,.55)',
    letterSpacing: '.7px', fontWeight: 500
  }}>BUILD · LEARN · EXPERIMENT · REPEAT</span>
</div>
```
