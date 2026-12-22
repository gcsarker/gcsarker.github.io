---
title: "Data-Driven Short-Term Load Forecasting for Multiple Locations: An Integrated Approach"
authors:
  - "Anik Baul"
  - "Gobinda Chandra Sarker"
  - "Prokash Sikder"
  - "Utpal Mozumder"
  - "Ahmed Abdelgawad"
date: "2024-01-26T00:00:00Z"
publication_types: ["article-journal"]
publication:
  name: "Big Data and Cognitive Computing"
  volume: "8"
  issue: "2"
  pages: "12"
abstract: "Short-term load forecasting (STLF) plays a crucial role in the planning, management, and stability of a country's power system operation. In this study, we have developed a novel approach that can simultaneously predict the load demand of different regions in Bangladesh. When making predictions for loads from multiple locations simultaneously, the overall accuracy of the forecast can be improved by incorporating features from the various areas while reducing the complexity of using multiple models. Accurate and timely load predictions for specific regions with distinct demographics and economic characteristics can assist transmission and distribution companies in properly allocating their resources. Bangladesh, being a relatively small country, is divided into nine distinct power zones for electricity transmission across the nation. In this study, we have proposed a hybrid model, combining the Convolutional Neural Network (CNN) and Gated Recurrent Unit (GRU), designed to forecast load demand seven days ahead for each of the nine power zones simultaneously. For our study, nine years of data from a historical electricity demand dataset (from January 2014 to April 2023) are collected from the Power Grid Company of Bangladesh (PGCB) website. Considering the nonstationary characteristics of the dataset, the Interquartile Range (IQR) method and load averaging are employed to deal effectively with the outliers. Then, for more granularity, this data set has been augmented with interpolation at every 1 h interval. The proposed CNN-GRU model, trained on this augmented and refined dataset, is evaluated against established algorithms in the literature, including Long Short-Term Memory Networks (LSTM), GRU, CNN-LSTM, CNN-GRU, and Transformer-based algorithms. Compared to other approaches, the proposed technique demonstrated superior forecasting accuracy in terms of mean absolute performance error (MAPE) and root mean squared error (RMSE). The dataset and the source code are openly accessible to motivate further research."
tags:
  - "Load Forecasting"
  - "Deep Learning"
featured: false
hugoblox:
  ids:
    doi: "10.3390/bdcc8020012"
---
