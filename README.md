# waste-water-WASTEWATER TREATMENT MONITORING SYSTEM

1. Project Description

The Wastewater Treatment Monitoring System is a C programming-based project used to monitor the quality of wastewater before and after treatment.

It measures three important parameters: BOD (Biochemical Oxygen Demand), COD (Chemical Oxygen Demand), and TSS (Total Suspended Solids).

The system calculates removal efficiency, checks outlet values against permissible limits, and provides recommendations to improve the treatment process.

2. Objectives

- To register wastewater sample details.
- To calculate BOD, COD and TSS removal efficiency.
- To check whether outlet values are within permissible limits.
- To identify treatment performance.
- To store and retrieve sample records.

3. Technologies Used

- Programming Language: C
- Compiler: GCC / Dev-C++
- Concepts Used: Structures, Functions, Arrays, Loops, Conditional Statements and File Handling.

4. Main Features

1. Register Wastewater Sample: Enter sample ID and inlet/outlet readings.
2. Calculate Removal Efficiency: Calculate the percentage of BOD, COD and TSS removed.
3. Check Outlet Limits: Compare outlet readings with permissible limits.
4. Display Records: View all registered sample details.
5. Search Sample: Find sample details using sample ID.
6. Save Records: Store sample information in a text file.
7. Load Previous Records: Retrieve previously saved sample details.

5. Parameters Used

- BOD: Measures the oxygen required by microorganisms to break down organic matter in water.
- COD: Measures the oxygen equivalent required to chemically oxidize pollutants in water.
- TSS: Measures the amount of suspended solid particles present in water.

6. Permissible Outlet Limits

Parameter| Permissible Limit
BOD| 30 mg/L
COD| 250 mg/L
TSS| 100 mg/L

7. Formula Used

Removal Efficiency (%) =

((Inlet Value - Outlet Value) / Inlet Value) × 100

8. How the Program Works

1. Start the program.
2. Load previously saved records.
3. Select an option from the menu.
4. Register wastewater sample readings.
5. Calculate removal efficiency.
6. Check outlet limits.
7. Display or search sample records.
8. Save the records.
9. Exit the program.

9. File Handling

The program uses a text file named "wastewater.txt" to save and retrieve sample records.

This helps maintain previously entered wastewater monitoring information even after the program is closed.

10. Conclusion

The Wastewater Treatment Monitoring System provides a simple and effective method for monitoring wastewater treatment performance. It calculates removal efficiency, checks permissible outlet limits and stores sample information. This project helps understand the application of C programming in environmental monitoring and wastewater treatment management.-