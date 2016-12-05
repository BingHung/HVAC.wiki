目前版本
<20161205> 過熱 (E-NTU) ，兩相 (LMHD)


# [1] Saturation Region Calculation

# [1-1] Initial Conditions
* 先所有有區域的熱傳量為 0 => (Qsat , Qsup , Qtot)
* 讀取基本幾何參數 => 計算衍伸幾何參數
* 讀取濕空氣的入狀態 (RH, DBT, mair, Patm)
* 讀取冷媒初始狀態 (Tri, xri, mref)

# [1-2] Calculate Sat Air Side heat transfer coefficient
* 這裡會根據不同的鰭片型式 ，用不同的經驗式 => 得到不同的 hco
 
# [1-3] Evap Sat refrigerant iteration
* 先假設 xre = 1 => 根據結果區分，Evap出口會在 Sat 或 Sup
* 這裡計算冷側熱傳係數，採用的是，xin , xre 的平均熱力性質 => hiL
* 在第一次假設中，先把全部面積 Ao 給了 Sat 
* 根據計算結果 ，如果 疊帶出來的 Q (Q2new) > 一開始假設的 Q (Qr)-> 在這個乾度變話，流量底下的最大兩相熱傳量 ，代表面及不夠散熱，會有過熱區
* [Status 1] Evap.exit 在 Sat , 把所有的面積給 Sat 計算，出口的乾度，疊算xre ，直到能量守恒
* [Status 2] Evap.exit 在 Sup ， 假設 xre.sat = 1 計算 Asat (A4) 的面積

# [1-4] Apply Dehumidification curve equation to get Air outlet properties 

# [2] Super heated Region Calculation

# [2-1] Bridge form Sat -> Sup
* 設定過熱區面積為 Asup = Atot - Asat

# [2-2] Calculate Sup Air Side heat transfer coefficient
* 讀取入口空氣乾球溫度，和大氣壓力，當做過熱區，空氣初始狀態，計算 ho 
* 這邊會用到 乾空氣鰭片經驗方程式，管排不同排列，得到不同 noho

# [2-3] Evap Sup refrigerant iteration
* 目的，是為了得到蒸發氣出口的冷媒狀態
* 疊代的方式，採用 "二分法"，冷媒出口溫度 (Trin (Ts) < Tsup < Tairin(DBT))
* 一開始第一次 Tsup =  (Tri + Tdry) / 2 
* 計算冷媒測熱傳系數
* 能量守恆時得到出口的冷媒溫度

# [2-4] Air properties of Sup calculations

# [3] Calculate Average Air properties 

 