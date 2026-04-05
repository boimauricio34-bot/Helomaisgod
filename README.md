-- Script simples para Anime Final Quest (celular)
local player = game.Players.LocalPlayer

-- Ataque automático a cada 0.2 segundos
spawn(function()
    while true do
        task.wait(0.2)
        -- Simula o clique na tela (ataque)
        game:GetService("VirtualUser"):Click(500, 500)
    end
end)

print("✅ Script rodando - ataque automático ativado!")
