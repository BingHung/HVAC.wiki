# Saturation Region Calculation

# Initial Conditions
* 先所有有區域的熱傳量為 0 => (Qsat , Qsup , Qtot)
* 讀取基本幾何參數 => 計算衍伸幾何參數
* 讀取濕空氣的入狀態 (RH, DBT, mair, Patm)
* 讀取冷媒初始狀態 (Tri, xri, mref)

# Calculate Sat Air Side heat transfer coefficient
* 這裡會根據不同的鰭片型式 ，用不同的經驗式 => 得到不同的 hco
 
# Evap refrigerant iteration
* 先假設 xre = 1 => 根據結果區分，Evap出口會在 Sat 或 Sup
* 這裡計算冷側熱傳係數，採用的是，xin , xre 的平均熱力性質 => hiL
* 在第一次假設中，先把全部面積 Ao 給了 Sat 
* 根據計算結果 ，如果 疊帶出來的 Q (Q2new) > 一開始假設的 Q (Qr)-> 在這個乾度變話，流量底下的最大兩相熱傳量 ，代表面及不夠散熱，會有過熱區
* [Status 1] Evap.exit 在 Sat , 把所有的面積給 Sat 計算，出口的乾度，疊算xre ，直到能量守恒
* [Status 2] Evap.exit 在 Sup ， 假設 xre.sat = 1 計算 Asat (A4) 的面積


 