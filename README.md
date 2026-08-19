-- CÁCH CHẬM (Truy vấn game.Players liên tục trong bộ nhớ)
for i = 1, 100 do
    print(game.Players.LocalPlayer.Name)
end

-- CÁCH NHANH (Lưu sẵn vào biến local)
local Players = game:GetService("Players")
local localPlayer = Players.LocalPlayer

for i = 1, 100 do
    print(localPlayer.Name)
end
