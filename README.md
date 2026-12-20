-- ================================================================
-- [[ KONFIGURASI DARI DEVELOPER ]]
-- ================================================================
local SYSTEM_ID  = _G.SKD_ID or "SKX-AYZ5-9431"
local PROJ_NAME  = _G.SKD_NAME or "d10 hub"
local GETKEY_URL = "https://sky-development-kohl.vercel.app/getkey/SKX-AYZ5-9431"

-- ================================================================
-- [[ ENGINE - SKY DEVELOPMENT ]]
-- ================================================================
local API_URL     = "https://sky-development-kohl.vercel.app/api/v1/verify"
local SAVE_FILE   = "skd_" .. SYSTEM_ID .. ".txt"
local HttpService = game:GetService("HttpService")
local HWID        = game:GetService("RbxAnalyticsService"):GetClientId()

local function SKD_Verify(key)
    local url = API_URL .. "?key=" .. key .. "&hwid=" .. HWID .. "&id=" .. SYSTEM_ID
    local ok, res = pcall(function()
        return game:HttpGet(url)
    end)
    if not ok then
        return false, "Não foi possível conectar ao servidor.", nil
    end
    local success, data = pcall(HttpService.JSONDecode, HttpService, res)
    if not success then
        return false, "Erro na resposta do servidor.", nil
    end
    return data.valid, data.message, data.script
end

local function SKD_Save(key)
    if writefile then
        pcall(writefile, SAVE_FILE, key)
    end
end

local function SKD_Load()
    if isfile and isfile(SAVE_FILE) then
        local ok, val = pcall(readfile, SAVE_FILE)
        return ok and val or ""
    end
    return ""
end

local function CopyToClipboard(text)
    local clip = setclipboard or toclipboard or set_clipboard
    if clip then
        local ok = pcall(clip, text)
        return ok
    end
    return false
end

-- ================================================================
-- [[ AUTO-LOAD: Verifica key salva antes de abrir a UI ]]
-- ================================================================
local savedKey = SKD_Load()
if savedKey ~= "" then
    local valid, msg, script = SKD_Verify(savedKey)
    if valid and script and script ~= "" then
        return loadstring(script)()
    end
    if writefile then pcall(writefile, SAVE_FILE, "") end
end

-- ================================================================
-- [[ UI: Rayfield Key Verification (Corrigido) ]]
-- ================================================================
local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

local Window = Rayfield:CreateWindow({
    Name = PROJ_NAME,
    LoadingTitle = "Sky Development | Key System",
    LoadingSubtitle = "Authenticating license...",
    ConfigurationSaving = { Enabled = false },
    Discord = { Enabled = false },
    KeySystem = false
})

local Tab = Window:CreateTab("Verification", 4483362458)
local userInputKey = ""

Tab:CreateSection("License Authentication")

Tab:CreateInput({
    Name = "License Key",
    PlaceholderText = "SK-XXXX-XXXX-XXXX",
    RemoveTextAfterFocusLost = false,
    Callback = function(value)
        userInputKey = tostring(value or "")
    end,
})

Tab:CreateButton({
    Name = "Verify & Execute",
    Callback = function()
        local key = userInputKey:match("^%s*(.-)%s*$")
        if key == "" then
            Rayfield:Notify({
                Title = "Key vazia",
                Content = "Insere a license key primeiro!",
                Duration = 3,
            })
            return
        end

        Rayfield:Notify({
            Title = "A verificar...",
            Content = "A contactar o servidor Sky Development...",
            Duration = 2,
        })

        local valid, msg, script = SKD_Verify(key)

        if valid and script and script ~= "" then
            SKD_Save(key)
            Rayfield:Notify({
                Title = "Acesso concedido",
                Content = "Key válida! A carregar o script...",
                Duration = 3,
            })
            task.wait(1.2)
            Rayfield:Destroy()
            loadstring(script)()
        else
            Rayfield:Notify({
                Title = "Acesso negado",
                Content = msg or "Key inválida ou expirada!",
                Duration = 5,
            })
        end
    end,
})

Tab:CreateButton({
    Name = "Get Key",
    Callback = function()
        if CopyToClipboard(GETKEY_URL) then
            Rayfield:Notify({
                Title = "Link copiado!",
                Content = "Abre o link no navegador para obter a key.",
                Duration = 4,
            })
        else
            Rayfield:Notify({
                Title = "Clipboard indisponível",
                Content = tostring(GETKEY_URL),
                Duration = 6,
            })
        end
    end,
})

Tab:CreateSection("Powered by Sky Development")
