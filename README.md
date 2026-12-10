# RFM Customer Segmentation with K-Means

## Overview
This project applies Recency, Frequency, and Monetary (RFM) analysis with K-Means to group customers by transaction behavior. The improved notebook builds the RFM table directly from transaction-level data and profiles the resulting clusters.

## Notebook
- [Original IBM K-Means notebook](IBM_2_KMeans_CustomerClustering.ipynb)
- [RFM segmentation workflow](RFM_Customer_Segmentation.ipynb) — transaction cleaning, customer-level RFM aggregation, log transformation, standardization, elbow and silhouette diagnostics, cluster profiling, PCA visualization, and CSV export.

## Dataset
Download the UCI Online Retail dataset and place it beside the notebook as `OnlineRetail.csv`. Expected fields include InvoiceDate, InvoiceNo, Quantity, UnitPrice, and CustomerID.

## Run
Open the improved notebook in Jupyter or Colab and execute all cells after installing dependencies.

## Limitations
Cluster IDs have no inherent business meaning. Interpret clusters from their profiles and validate stability before using them for customer campaigns. The notebook excludes non-positive quantity/price rows; production handling of returns and cancellations should be defined with the business.
