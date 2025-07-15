## 📊 Results

The preprocessing steps significantly improved the ECG signal quality and enabled accurate R-peak detection. Below is a visualization of each step from raw signal to QRS detection

<img width="1145" height="647" alt="ecg_implementation_results" src="https://github.com/user-attachments/assets/f2467407-e512-423e-a26f-1bc25f4007c7" />


**Figure:**
1. Raw ECG Signal  
2. After Baseline Wander Removal  
3. After High-Frequency Noise Removal  
4. After Power Line Interference Removal  
5. Smoothed Signal for R-Peak Detection  
6. Final Filtered ECG Signal with R-Peaks Marked

The pipeline results in a clear signal and accurate heart rate estimation using detected R-R intervals.
