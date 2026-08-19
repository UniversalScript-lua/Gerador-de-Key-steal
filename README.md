--[[
    Steal a brainrot | Noobzinx scripts
    🔑 GERADOR DE KEYS (Script separado)
]]

local Players = game:GetService("Players")
local HttpService = game:GetService("HttpService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local ARQUIVO_KEYS = "Noobzinx_keys_database.txt"
local ARQUIVO_KEYS_ATIVADAS = "Noobzinx_keys_ativadas.txt"

if not _G.KeysDatabase then _G.KeysDatabase = {} end
if not _G.KeysAtivadas then _G.KeysAtivadas = {} end

-- Persistência
local function salvarBancoKeys()
    pcall(function()
        writefile(ARQUIVO_KEYS, HttpService:JSONEncode(_G.KeysDatabase))
    end)
end

local function carregarBancoKeys()
    pcall(function()
        if isfile(ARQUIVO_KEYS) then
            local banco = HttpService:JSONDecode(readfile(ARQUIVO_KEYS))
            for key, info in pairs(banco) do
                _G.KeysDatabase[key] = info
            end
        end
    end)
end

local function carregarKeysAtivadas()
    pcall(function()
        if isfile(ARQUIVO_KEYS_ATIVADAS) then
            local banco = HttpService:JSONDecode(readfile(ARQUIVO_KEYS_ATIVADAS))
            for key, info in pairs(banco) do
                _G.KeysAtivadas[key] = info
            end
        end
    end)
end

carregarBancoKeys()
carregarKeysAtivadas()

-- Hash
local function calcularHash(key)
    local hash = 0
    for i = 1, #key do
        hash = (hash * 31 + string.byte(key, i)) % 1000000007
    end
    return hash
end

-- Gerar código válido
local function gerarCodigoValido(tipo)
    local caracteres = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
    local codigo = ""
    local tentativas = 0
    
    repeat
        codigo = ""
        for i = 1, 8 do
            local idx = math.random(1, #caracteres)
            codigo = codigo .. string.sub(caracteres, idx, idx)
        end
        
        local keyCompleta = "NOOBZINX-" .. tipo .. "-" .. codigo
        local hash = calcularHash(keyCompleta)
        local digitoVerificador = hash % 10
        
        if tipo == "VIP" then
            if digitoVerificador % 2 == 0 then break end
        else
            if digitoVerificador % 2 ~= 0 then break end
        end
        
        tentativas = tentativas + 1
    until tentativas > 100
    
    return codigo
end

-- Gerar Key única
local function gerarKeyUnica(tipo)
    local sufixo = ""
    if tipo == "VIP Permanente" then
        sufixo = "VIP"
    else
        local dias = string.match(tipo, "(%d+)") or "1"
        sufixo = dias .. "D"
    end
    
    local key = ""
    local tentativas = 0
    repeat
        local codigo = gerarCodigoValido(sufixo)
        key = "NOOBZINX-" .. sufixo .. "-" .. codigo
        tentativas = tentativas + 1
    until _G.KeysDatabase[key] == nil or tentativas > 100
    
    return key
end

-- Interface
local SG = Instance.new("ScreenGui")
SG.Name = "NoobzinxKeyGenerator"
SG.ResetOnSpawn = false
SG.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
SG.Parent = PlayerGui

local MF = Instance.new("Frame")
MF.Size = UDim2.new(0, 320, 0, 420)
MF.Position = UDim2.new(0.5, -160, 0.5, -210)
MF.BackgroundColor3 = Color3.fromRGB(10, 10, 12)
MF.BorderSizePixel = 0
MF.Active = true
MF.Draggable = true
MF.ZIndex = 10
MF.Parent = SG

local Borda = Instance.new("UIStroke")
Borda.Color = Color3.fromRGB(255, 0, 0)
Borda.Thickness = 3
Borda.Parent = MF

-- Título
local Titulo = Instance.new("TextLabel")
Titulo.Size = UDim2.new(1, 0, 0, 35)
Titulo.Position = UDim2.new(0, 0, 0, 10)
Titulo.BackgroundTransparency = 1
Titulo.Text = "🔑 Gerador de Keys"
Titulo.TextColor3 = Color3.new(1, 1, 1)
Titulo.Font = Enum.Font.GothamBold
Titulo.TextSize = 18
Titulo.ZIndex = 11
Titulo.Parent = MF

-- Seleção de tipo
local tiposKeys = {"VIP Permanente", "1 Dia (24h)", "2 Dias", "3 Dias", "4 Dias", "5 Dias", "6 Dias", "7 Dias"}
local tipoSelecionado = "VIP Permanente"

local DropdownBtn = Instance.new("TextButton")
DropdownBtn.Size = UDim2.new(0.8, 0, 0, 30)
DropdownBtn.Position = UDim2.new(0.1, 0, 0, 55)
DropdownBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
DropdownBtn.BorderSizePixel = 0
DropdownBtn.Text = "VIP Permanente"
DropdownBtn.TextColor3 = Color3.new(1, 1, 1)
DropdownBtn.Font = Enum.Font.Gotham
DropdownBtn.TextSize = 14
DropdownBtn.ZIndex = 11
DropdownBtn.Parent = MF

local DropdownList = Instance.new("Frame")
DropdownList.Size = UDim2.new(0.8, 0, 0, 0)
DropdownList.Position = UDim2.new(0.1, 0, 0, 87)
DropdownList.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
DropdownList.BorderSizePixel = 0
DropdownList.Visible = false
DropdownList.ClipsDescendants = true
DropdownList.ZIndex = 12
DropdownList.Parent = MF

for i, opt in ipairs(tiposKeys) do
    local optBtn = Instance.new("TextButton")
    optBtn.Size = UDim2.new(1, 0, 0, 28)
    optBtn.Position = UDim2.new(0, 0, 0, (i-1)*28)
    optBtn.BackgroundColor3 = i % 2 == 0 and Color3.fromRGB(35, 35, 35) or Color3.fromRGB(40, 40, 40)
    optBtn.BorderSizePixel = 0
    optBtn.Text = opt
    optBtn.TextColor3 = Color3.new(1, 1, 1)
    optBtn.Font = Enum.Font.Gotham
    optBtn.TextSize = 13
    optBtn.ZIndex = 12
    optBtn.Parent = DropdownList
    optBtn.MouseButton1Click:Connect(function()
        tipoSelecionado = opt
        DropdownBtn.Text = opt
        DropdownList.Visible = false
        DropdownList.Size = UDim2.new(0.8, 0, 0, 0)
    end)
end

DropdownBtn.MouseButton1Click:Connect(function()
    if DropdownList.Visible then
        DropdownList.Visible = false
        DropdownList.Size = UDim2.new(0.8, 0, 0, 0)
    else
        DropdownList.Visible = true
        DropdownList.Size = UDim2.new(0.8, 0, 0, #tiposKeys * 28)
    end
end)

-- Key gerada
local KeyGerada = Instance.new("TextLabel")
KeyGerada.Size = UDim2.new(0.8, 0, 0, 35)
KeyGerada.Position = UDim2.new(0.1, 0, 0, 100)
KeyGerada.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
KeyGerada.BorderSizePixel = 0
KeyGerada.Text = "🔑 Clique em GERAR"
KeyGerada.TextColor3 = Color3.fromRGB(200, 200, 200)
KeyGerada.Font = Enum.Font.Gotham
KeyGerada.TextSize = 11
KeyGerada.TextWrapped = true
KeyGerada.ZIndex = 11
KeyGerada.Parent = MF

-- Botão Gerar
local BtnGerar = Instance.new("TextButton")
BtnGerar.Size = UDim2.new(0.6, 0, 0, 35)
BtnGerar.Position = UDim2.new(0.2, 0, 0, 145)
BtnGerar.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
BtnGerar.BorderSizePixel = 0
BtnGerar.Text = "GERAR KEY"
BtnGerar.TextColor3 = Color3.new(1, 1, 1)
BtnGerar.Font = Enum.Font.GothamBold
BtnGerar.TextSize = 14
BtnGerar.ZIndex = 11
BtnGerar.Parent = MF

-- Botão Copiar
local BtnCopiar = Instance.new("TextButton")
BtnCopiar.Size = UDim2.new(0.6, 0, 0, 30)
BtnCopiar.Position = UDim2.new(0.2, 0, 0, 188)
BtnCopiar.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
BtnCopiar.BorderSizePixel = 0
BtnCopiar.Text = "COPIAR KEY"
BtnCopiar.TextColor3 = Color3.new(1, 1, 1)
BtnCopiar.Font = Enum.Font.GothamBold
BtnCopiar.TextSize = 13
BtnCopiar.ZIndex = 11
BtnCopiar.Parent = MF

-- Área de verificação
local CampoVerificar = Instance.new("TextBox")
CampoVerificar.Size = UDim2.new(0.8, 0, 0, 30)
CampoVerificar.Position = UDim2.new(0.1, 0, 0, 230)
CampoVerificar.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
CampoVerificar.BorderSizePixel = 0
CampoVerificar.PlaceholderText = "Cole a Key para verificar"
CampoVerificar.PlaceholderColor3 = Color3.fromRGB(100, 100, 100)
CampoVerificar.TextColor3 = Color3.new(1, 1, 1)
CampoVerificar.Font = Enum.Font.Gotham
CampoVerificar.TextSize = 12
CampoVerificar.ZIndex = 11
CampoVerificar.Parent = MF

local BtnVerificar = Instance.new("TextButton")
BtnVerificar.Size = UDim2.new(0.6, 0, 0, 30)
BtnVerificar.Position = UDim2.new(0.2, 0, 0, 268)
BtnVerificar.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
BtnVerificar.BorderSizePixel = 0
BtnVerificar.Text = "VERIFICAR KEY"
BtnVerificar.TextColor3 = Color3.new(1, 1, 1)
BtnVerificar.Font = Enum.Font.GothamBold
BtnVerificar.TextSize = 13
BtnVerificar.ZIndex = 11
BtnVerificar.Parent = MF

local StatusVerificacao = Instance.new("TextLabel")
StatusVerificacao.Size = UDim2.new(0.8, 0, 0, 60)
StatusVerificacao.Position = UDim2.new(0.1, 0, 0, 308)
StatusVerificacao.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
StatusVerificacao.BorderSizePixel = 0
StatusVerificacao.Text = "STATUS DA KEY"
StatusVerificacao.TextColor3 = Color3.new(200, 200, 200)
StatusVerificacao.Font = Enum.Font.Gotham
StatusVerificacao.TextSize = 12
StatusVerificacao.TextWrapped = true
StatusVerificacao.ZIndex = 11
StatusVerificacao.Parent = MF

local keyAtual = ""

BtnGerar.MouseButton1Click:Connect(function()
    local key = gerarKeyUnica(tipoSelecionado)
    keyAtual = key
    
    local tempo = 0
    if tipoSelecionado == "VIP Permanente" then
        tempo = -1
    else
        local dias = tonumber(string.match(tipoSelecionado, "(%d+)")) or 1
        tempo = dias * 86400
    end
    
    _G.KeysDatabase[key] = {
        tipo = tipoSelecionado,
        tempoRestante = tempo,
        dataCriacao = os.time()
    }
    salvarBancoKeys()
    
    KeyGerada.Text = "🔑 " .. key
    KeyGerada.TextColor3 = Color3.fromRGB(0, 255, 100)
end)

BtnCopiar.MouseButton1Click:Connect(function()
    if keyAtual ~= "" then
        setclipboard(keyAtual)
        KeyGerada.Text = "📋 COPIADO!"
        KeyGerada.TextColor3 = Color3.fromRGB(0, 200, 255)
        task.wait(2)
        KeyGerada.Text = "🔑 " .. keyAtual
        KeyGerada.TextColor3 = Color3.fromRGB(0, 255, 100)
    end
end)

BtnVerificar.MouseButton1Click:Connect(function()
    local keyVerificar = string.upper(string.gsub(CampoVerificar.Text, "^%s*(.-)%s*$", "%1"))
    
    if keyVerificar == "" then
        StatusVerificacao.Text = "❌ DIGITE UMA KEY!"
        StatusVerificacao.TextColor3 = Color3.fromRGB(255, 255, 0)
        return
    end
    
    if not _G.KeysDatabase[keyVerificar] then
        StatusVerificacao.Text = "❌ KEY INVÁLIDA!"
        StatusVerificacao.TextColor3 = Color3.fromRGB(255, 0, 0)
        return
    end
    
    local keyData = _G.KeysDatabase[keyVerificar]
    
    if _G.KeysAtivadas[keyVerificar] then
        local infoAtivacao = _G.KeysAtivadas[keyVerificar]
        
        if keyData.tipo == "VIP Permanente" then
            StatusVerificacao.Text = "🔴 KEY JÁ ATIVADA!\nTipo: VIP Permanente"
            StatusVerificacao.TextColor3 = Color3.fromRGB(255, 60, 60)
        elseif infoAtivacao.dataExpiracao then
            if infoAtivacao.dataExpiracao > os.time() then
                local tempoRestante = infoAtivacao.dataExpiracao - os.time()
                local dias = math.floor(tempoRestante / 86400)
                local horas = math.floor((tempoRestante % 86400) / 3600)
                StatusVerificacao.Text = "🔴 KEY JÁ ATIVADA!\nTempo restante: " .. dias .. "d " .. horas .. "h"
                StatusVerificacao.TextColor3 = Color3.fromRGB(255, 60, 60)
            else
                StatusVerificacao.Text = "🟠 KEY EXPIRADA!"
                StatusVerificacao.TextColor3 = Color3.fromRGB(255, 165, 0)
            end
        end
    else
        StatusVerificacao.Text = "✅ KEY DISPONÍVEL!\nTipo: " .. keyData.tipo
        StatusVerificacao.TextColor3 = Color3.fromRGB(0, 255, 100)
    end
end)

print("✅ GERADOR DE KEYS CARREGADO!")
