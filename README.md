project Description:
       This project focuses on segmenting application users based on their behavior using clustering techniques. 
       By analyzing user activity patterns, we identify distinct groups such as high-value users, moderate users, and at-risk users
       to support data-driven business decisions.

Dataset includes:
        1.user_id
        2.Age
        3.Gender
        4.Country
        5.Device_type
        6.App_version
        7.Sessions_per_week
        8.Avg_session_duration_min
        9.Daily_active_minutes
        10.Feature_clicks_per_session
        11.Notifications_opened_per_week
        12.In_app_search_count
        12.Pages_viewed_per_session
        13.Crash_events_last_30_days
        14.Support_tickets_raised
        15.Days_since_last_login
        16.Subscription_type
        17.Ads_clicked_last_30_days
        18.Content_downloads
        19.Social_shares
        20.Rating_given
        21.Churn_risk_score
        22.Engagement_score
        23.Account_age_days
        24.Marketing source
        
Technologies used:
        1.Python 
        2.Pandas & NumPy
        3.Matplotlib & Seaborn
        4.Scikit-learn

  Project Workflow
       1. Data Preprocessing
               Handled missing values using mean imputation
               Removed duplicate records
               Detected and treated outliers using IQR method
               Standardized numerical features  
       2. Exploratory Data Analysis (EDA)
               Distribution analysis of features
               Correlation analysis
               Visualization using histograms and barplots,lineplots

      3. Feature Engineering
              Selected relevant behavioral metrics
              Scaling numerical features for clustering  

      4. Dimensionality reduction
              PCA is used for dimensionality reduction.

      5.Clustering
              Applied K-Means clustering algorithm
              Used Elbow Method to determine optimal clusters
              Evaluated clusters using Silhouette Score  

      6.Cluster Profiling
        Users were segmented into groups such as:
              High engagement Users (Highly active and engaged)
              Moderate Users (Average engagement)
              Low engagement users (Low activity)
              Ocaasional users

      7.Business Insights
             High-value users can be targeted with loyalty programs
             Moderate users can be nurtured with engagement strategies
             Low engagement users need retention campaigns        









































        
        












        
