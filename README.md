Autoencoder for Credit Card Fraud Detection
Unsupervised Anomaly Detection Approach

This notebook implements an Autoencoder-based fraud detection system using unsupervised learning. The autoencoder learns normal transaction patterns and identifies fraud as anomalies based on reconstruction error.

🎯Key Features:

Unsupervised Learning: Trains only on normal transactions

Anomaly Detection: Uses reconstruction error for fraud identification

Encoder-Decoder Architecture: Compresses and reconstructs transaction features

Threshold-based Classification: Automatic anomaly threshold calculation

Model Architecture:

Input → Encoder(64→32→16) → Latent Space → Decoder(32→64→Input) → Reconstruction

🔍 Detection Method:

1.Train autoencoder on normal transactions only

2.Calculate reconstruction errors for all transactions

3.Set threshold at 95th percentile of normal errors

4.Classify high reconstruction error as fraud
