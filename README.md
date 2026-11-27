
-- ============================================================================
-- LuaProtect Client Runner / Loader (Deobfuscated)
-- ============================================================================

local loaderNotice = "This is only the Loader which has no value, so you wasted your time"
local checkpoint = 0 -- stripped/zeroed in production loader

-- [1] Fatal Error Reporting UI

local function reportFatalError(err)
    local firstLine = string.match(tostring(err), "^[^\r\n]*") or ""
    local message = "LuaProtect could not start: " .. string.sub(firstLine, 1, 220) .. (checkpoint > 0 and (" (checkpoint " .. checkpoint .. ")") or "") .. " - please re-execute the script."
    pcall(warn, "[LuaProtect] " .. message)
    pcall(function()
        local guiParent = nil
        if gethui then
            pcall(function()
                guiParent = gethui()
            end)
        end
        guiParent = guiParent or game:GetService("CoreGui")
        local fatalGui = Instance.new("ScreenGui")
        fatalGui.Name = "LuaProtectFatal"
        fatalGui.ResetOnSpawn = false
        fatalGui.DisplayOrder = 30
        local fatalLabel = Instance.new("TextLabel")
        fatalLabel.AnchorPoint = Vector2.new(1, 1)
        fatalLabel.Position = UDim2.new(1, -16, 1, -16)
        fatalLabel.Size = UDim2.new(0, 340, 0, 0)
        fatalLabel.AutomaticSize = Enum.AutomaticSize.Y
        fatalLabel.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        fatalLabel.TextColor3 = Color3.fromRGB(255, 120, 120)
        fatalLabel.TextWrapped = true
        fatalLabel.TextXAlignment = Enum.TextXAlignment.Left
        fatalLabel.TextSize = 14
        fatalLabel.Font = Enum.Font.Code
        fatalLabel.Text = message
        fatalLabel.Parent = fatalGui
        fatalGui.Parent = guiParent
        task.delay(15, function()
            fatalGui:Destroy()
        end)
    end)
end
local mainOk, mainErr = xpcall(function()
    -- [2] Environment & Worker-Thread Loadstring Isolation

    local bootStartClock = os.clock()
    local timingEnabled = false
    pcall(function()
        timingEnabled = getgenv and getgenv().LUAPROTECT_TIMING == true or false
    end)
    local function getGenvSafe()
        if not getgenv then
            return nil
        end
        local ok, env = pcall(getgenv)
        if ok and type(env) == "table" then
            return env
        end
        return nil
    end
    local getfenvAvailable = nil
    local function getfenvSafe(level)
        if not getfenv then
            return nil, "sandboxed"
        end
        if getfenvAvailable == false then
            return nil, "sandboxed"
        end
        local targetLevel = level or 1
        local fenvOk, fenvResult = pcall(getfenv, targetLevel)
        if not fenvOk then
            local errLower = tostring(fenvResult):lower()
            if targetLevel > 1 and errLower:find("invalid level", 1, true) then
                return nil, "range"
            end
            getfenvAvailable = false
            return nil, "sandboxed"
        end
        getfenvAvailable = true
        if type(fenvResult) == "table" then
            return fenvResult, "ok"
        end
        return nil, "ok"
    end
    local genv = getGenvSafe()
    local rawLoadstring = loadstring or (genv and genv.loadstring)
    local rawLoad = load or (genv and genv.load)
    local compileFunc = rawLoadstring or rawLoad or loadstring or load
    local workerQueue = {
        jobs = {},
        alive = true,
        lastBeat = os.clock(),
    }
    local initialThreadIdentity
    pcall(function()
        if getthreadidentity then
            initialThreadIdentity = getthreadidentity()
        end
    end)
    local compileInWorker
    local function wrapEnvLoadstring(targetFn, chunkName)
        if type(setfenv) ~= "function" or type(getfenv) ~= "function" then
            return
        end
        local fenvOk2, baseEnv = pcall(getfenv, targetFn)
        if not fenvOk2 or type(baseEnv) ~= "table" then
            return
        end
        local function wrappedLoadstring(source, name, ...)
            if type(source) == "string" and coroutine.running() ~= workerQueue.thread then
                local workerResult = compileInWorker(source, type(name) == "string" and name ~= "" and name or chunkName)
                if workerResult then
                    if workerResult.ok then
                        return workerResult.fn, workerResult.err
                    end
                    return nil, tostring(workerResult.fn)
                end
            end
            local origLoader = baseEnv.loadstring or baseEnv.load
            if origLoader then
                return origLoader(source, name, ...)
            end
            return nil, "loadstring() is not available"
        end
        local proxyEnv = setmetatable({ loadstring = wrappedLoadstring, load = wrappedLoadstring }, {
            __index = baseEnv,
            __newindex = function(tbl, key, val)
                baseEnv[key] = val
            end,
        })
        pcall(setfenv, targetFn, proxyEnv)
    end
    pcall(function()
        task.spawn(function()
            workerQueue.thread = coroutine.running()
            while workerQueue.alive do
                workerQueue.lastBeat = os.clock()
                local job = table.remove(workerQueue.jobs, 1)
                while job do
                    job.picked = true
                    if job.run then
                        local runJob = job
                        task.spawn(function()
                            local runOk, runErr = xpcall(runJob.fn, runJob.handler, table.unpack(runJob.args, 1, runJob.args.n))
                            runJob.ok, runJob.err = runOk, runErr
                            runJob.done = true
                        end)
                    else
                        local compileOk, compiledFn, compileErr = pcall(compileFunc or loadstring, job.src, job.name)
                        if compileOk and type(compiledFn) == "function" then
                            pcall(wrapEnvLoadstring, compiledFn, job.name)
                        end
                        job.ok, job.fn, job.err = compileOk, compiledFn, compileErr
                        job.done = true
                    end
                    job = table.remove(workerQueue.jobs, 1)
                end
                if workerQueue.needed == false then
                    workerQueue.alive = false
                    break
                end
                if workerQueue.stale and workerQueue.stale() then
                    workerQueue.alive = false
                    break
                end
                task.wait()
            end
        end)
    end)
    local function needsWorkerIsolation()
        local pcallOk, result = pcall(function()
            if getthreadidentity and type(initialThreadIdentity) == "number" then
                local idOk, currentId = pcall(getthreadidentity)
                if idOk and type(currentId) == "number" and currentId < initialThreadIdentity then
                    return true
                end
            end
            local probeFn = (compileFunc or loadstring)("local okL = pcall(loadstring, 'return 1') return okL, __LP_FK ~= nil", "=lpprobe")
            if type(probeFn) ~= "function" then
                return false
            end
            local probeOk, loadOk, sawFk = pcall(probeFn)
            if not probeOk then
                return false
            end
            if not loadOk then
                return true
            end
            local probeGenv = getGenvSafe()
            local hasFkInEnv = (probeGenv and probeGenv.__LP_FK ~= nil) or (_G ~= nil and _G.__LP_FK ~= nil)
            return hasFkInEnv and not sawFk
        end)
        return pcallOk and result == true
    end
    compileInWorker = function(src, label)
        local queue = workerQueue
        if queue.needed == nil then
            queue.needed = needsWorkerIsolation()
            if not queue.needed then
                queue.alive = false
            end
        end
        if not queue.needed then
            return nil
        end
        if not queue.alive or os.clock() - queue.lastBeat > 2 then
            return nil
        end
        local compileJob = { src = src, name = label }
        queue.jobs[#queue.jobs + 1] = compileJob
        local startTime = os.clock()
        while not compileJob.done do
            if not compileJob.picked and os.clock() - startTime > 3 then
                for idx, queuedJob in ipairs(queue.jobs) do
                    if queuedJob == compileJob then
                        table.remove(queue.jobs, idx)
                        break
                    end
                end
                return nil
            end
            if os.clock() - startTime > 90 then
                return nil
            end
            task.wait()
        end
        return compileJob
    end
    local function runInWorker(fn, errHandler, ...)
        local runQueue = workerQueue
        if not runQueue.needed or not runQueue.alive or os.clock() - runQueue.lastBeat > 2 then
            return nil
        end
        local execJob = { run = true, fn = fn, handler = errHandler, args = table.pack(...) }
        runQueue.jobs[#runQueue.jobs + 1] = execJob
        local waitStart = os.clock()
        while not execJob.done do
            if not execJob.picked and os.clock() - waitStart > 3 then
                for idx, queuedJob in ipairs(runQueue.jobs) do
                    if queuedJob == execJob then
                        table.remove(runQueue.jobs, idx)
                        break
                    end
                end
                return nil
            end
            task.wait()
        end
        return execJob
    end

    -- [3] Loadstring Hook & Native Closure Tamper Detection

    local function isLuaClosureFunc(func)
        if type(func) ~= "function" then
            return false
        end
        local lOk, lRes = pcall(function() return islclosure ~= nil and islclosure(func) end)
        if lOk and lRes == true then
            return true, "islclosure"
        end
        local cOk, cRes = pcall(function()
            if iscclosure == nil then
                return nil
            end
            return iscclosure(func)
        end)
        if cOk and cRes == false then
            return true, "iscclosure=false"
        end
        return false
    end
    local function isCompileHooked()
        local hooked, reason = false, nil
        pcall(function()
            local chkOk, chkReason = isLuaClosureFunc(compileFunc)
            if chkOk then
                hooked, reason = true, chkReason
            end
        end)
        return hooked, reason
    end
    local blockOnNccHook = false
    local tamperReported = false
    local function detectNativeClosureTamper()
        local detected, tamperReason = false, nil
        pcall(function()
            if iscclosure == nil then
                return
            end
            local isCOk, isCRes = pcall(iscclosure, compileFunc)
            if not isCOk or isCRes ~= true then
                return
            end
            local infoOk, numUpvals = pcall(function() return debug and debug.info and debug.info(compileFunc, "u") end)
            if infoOk and type(numUpvals) == "number" and numUpvals > 0 then
                detected, tamperReason = true, "ncc:nups=" .. numUpvals
                return
            end
            local upOk, upVal = pcall(function() return debug and debug.getupvalue and (debug.getupvalue(compileFunc, 1)) end)
            if upOk and upVal ~= nil then
                detected, tamperReason = true, "ncc:getupvalue"
                return
            end
            local upsOk, upvals = pcall(function()
                local getUpvalsFn = (debug and debug.getupvalues) or getupvalues
                return getUpvalsFn and getUpvalsFn(compileFunc) or nil
            end)
            if upsOk and type(upvals) == "table" and next(upvals) ~= nil then
                detected, tamperReason = true, "ncc:getupvalues"
            end
        end)
        return detected, tamperReason
    end

    -- [4] Telemetry, Garbage Collection & Heartbeat Frame Monitor

    local milestoneTimes, milestoneTrail, perfReported = {}, {}, false
    local sessionDiag = {
        tries = 0,
        netMs = 0,
        keyMs = 0,
        t0 = os.clock(),
        trail = {},
    }
    function sessionDiag.note(noteMsg)
        local trail = sessionDiag.trail
        trail[#trail + 1] = "+" .. tostring(math.floor(os.clock() - sessionDiag.t0)) .. "s " .. tostring(noteMsg):gsub("%s+", " "):sub(1, 160)
        if #trail > 8 then
            table.remove(trail, 1)
        end
    end
    local decryptMetrics = { ms = 0 }
    decryptMetrics.gc = function()
        pcall(task.spawn, function()
            for gcStep = 1, 40 do
                local stepOk, gcDone = pcall(collectgarbage, "step", 64)
                if not stepOk or gcDone then
                    break
                end
                task.wait()
            end
        end)
    end
    local function markCheckpoint(phaseName)
        local elapsedMs = (os.clock() - bootStartClock) * 1000
        if milestoneTimes[phaseName] == nil then
            milestoneTimes[phaseName] = elapsedMs
        end
        if #milestoneTrail < 24 then
            milestoneTrail[#milestoneTrail + 1] = { phaseName, elapsedMs }
        end
        if timingEnabled then
            local heapKb = 0
            pcall(function()
                heapKb = collectgarbage("count")
            end)
            local logLine = string.format("[LuaProtect] %-20s %8.1f ms  heap %7.1f MB", phaseName, elapsedMs, heapKb / 1024)
            print(logLine)
            pcall(function()
                if not appendfile then
                    return
                end
                if isfile and not isfile("luaprotect-timing.txt") and writefile then
                    writefile("luaprotect-timing.txt", "")
                end
                if phaseName == "setup 1" and readfile and writefile then
                    local readOk, existingLog = pcall(readfile, "luaprotect-timing.txt")
                    if readOk and type(existingLog) == "string" and #existingLog > 131072 then
                        writefile("luaprotect-timing.txt", "")
                    end
                end
                appendfile("luaprotect-timing.txt", logLine .. "\n")
            end)
        end
    end
    local frameMonitor = {
        base = {},
        n = 0,
        last = os.clock(),
        win = nil,
        conn = nil,
    }
    pcall(function()
        frameMonitor.conn = game:GetService("RunService").Heartbeat:Connect(function()
            local now = os.clock()
            local deltaMs = (now - frameMonitor.last) * 1000
            frameMonitor.last = now
            local windowCb = frameMonitor.win
            if windowCb then
                return windowCb(deltaMs, now)
            end
            local bucket = math.min(100, math.floor(deltaMs / 2))
            frameMonitor.base[bucket] = (frameMonitor.base[bucket] or 0) + 1
            frameMonitor.n = frameMonitor.n + 1
        end)
        task.delay(180, function()
            if not frameMonitor.win and frameMonitor.conn then
                frameMonitor.conn:Disconnect()
            end
        end)
    end)
    markCheckpoint("setup 1")

    -- [5] Roblox Services, Player Context & Runner Configuration

    local HttpService = game:GetService("HttpService")
    local rawJsonEncode = HttpService.JSONEncode
    local function jsonEncode(payload)
        if type(rawJsonEncode) == "function" then
            return rawJsonEncode(HttpService, payload)
        end
        return HttpService:JSONEncode(payload)
    end
    local TweenService = game:GetService("TweenService")
    local CoreGui = game:GetService("CoreGui")
    local Players = game:GetService("Players")
    local localPlayer = Players.LocalPlayer
    if not localPlayer then
        while not Players.LocalPlayer do
            task.wait()
        end
        localPlayer = Players.LocalPlayer
    end
    local playerName = localPlayer.Name
    local userId = localPlayer.UserId
    local placeId = game.PlaceId
    local jobId = game.JobId
    local gameId = game.GameId
    local runnerConfig = {}
    pcall(function()
        runnerConfig = (typeof(_LP_CONFIG) == "table" and _LP_CONFIG) or (typeof(_LP_RUNNER_CONFIG) == "table" and _LP_RUNNER_CONFIG) or (typeof(getgenv) == "function" and getgenv()._LP_RUNNER_CONFIG) or (typeof(shared) == "table" and shared._LP_RUNNER_CONFIG) or (typeof(_G) == "table" and _G._LP_RUNNER_CONFIG) or (typeof(getrenv) == "function" and getrenv()._LP_RUNNER_CONFIG) or {}
    end)
    pcall(function()
        if typeof(getgenv) == "function" then
            getgenv()._LP_RUNNER_CONFIG = nil
        end
    end)
    pcall(function()
        if typeof(shared) == "table" then
            shared._LP_RUNNER_CONFIG = nil
        end
    end)
    pcall(function()
        if typeof(_G) == "table" then
            _G._LP_RUNNER_CONFIG = nil
        end
    end)
    local function getConfigValue(cfgKey, defaultVal)
        local placeholder = "{{" .. cfgKey .. "}}"
        local cfgVal = runnerConfig[cfgKey]
        if cfgVal ~= nil and cfgVal ~= "" and cfgVal ~= placeholder then
            return tostring(cfgVal)
        end
        if defaultVal ~= nil and defaultVal ~= "" and defaultVal ~= placeholder then
            return defaultVal
        end
        return nil
    end
    local hostUrl = getConfigValue("HOST_URL", "https://exec.luaprotect.dev") or "https://exec.luaprotect.dev"
    local wsUrl = getConfigValue("WS_URL", "wss://exec.luaprotect.dev/ws") or "wss://exec.luaprotect.dev/ws"
    local fallbackHosts, fallbackHostIndex, wsScheme = {}, 1, "wss"
    do
        local parsedScheme, parsedHost = wsUrl:match("^(wss?)://([^/:]+)")
        if parsedScheme and parsedHost and parsedHost:match("%.luaprotect%.dev$") and not parsedHost:find("staging", 1, true) then
            wsScheme = parsedScheme
            fallbackHosts[1] = parsedHost
            for idx, candidateHost in ipairs({ "exec.luaprotect.dev", "api.luaprotect.dev", "cdn.luaprotect.dev" }) do
                if candidateHost ~= parsedHost then
                    fallbackHosts[#fallbackHosts + 1] = candidateHost
                end
            end
        end
    end
    local function rotateWsHost()
        if #fallbackHosts < 2 then
            return
        end
        fallbackHostIndex = fallbackHostIndex % #fallbackHosts + 1
        wsUrl = wsScheme .. "://" .. fallbackHosts[fallbackHostIndex] .. "/ws"
    end
    local function rotateAllHosts()
        if #fallbackHosts < 2 then
            return
        end
        if not hostUrl:match("^https://[%w%.%-]+%.luaprotect%.dev$") or hostUrl:find("staging", 1, true) then
            return
        end
        rotateWsHost()
        hostUrl = "https://" .. fallbackHosts[fallbackHostIndex]
    end
    local scriptId = getConfigValue("SCRIPT_ID", "TrQhGLajbtsI1znY") or ""
    local scriptName = getConfigValue("SCRIPT_NAME", "mainbf") or ""
    local isContinuousReconnect = ((runnerConfig.CONTINUOUS_RECONNECT ~= nil and runnerConfig.CONTINUOUS_RECONNECT ~= "") and runnerConfig.CONTINUOUS_RECONNECT or "0") == "1"
    local handoffRunnerId = getConfigValue("HANDOFF_RUNNER_ID", "") or ""
    local handoffKey = getConfigValue("HANDOFF_KEY", "") or ""
    local handoffRunId = getConfigValue("HANDOFF_RUN_ID", "") or ""
    local handoffSessionId = getConfigValue("HANDOFF_SESSION_ID", "") or ""
    local runnerKey = getConfigValue("RUNNER_KEY", "df2663c2b9a21cfac9c07b70cea506b1858d079e51a3855b8e5b6d548ea1eed7") or ""
    local runnerId = getConfigValue("RUNNER_ID", "c59b425e490af98af4e7f8f1e31d3323") or ""
    local keyFlowUrl = getConfigValue("KEY_FLOW_URL", "") or ""
    local discordInviteUrl = getConfigValue("DISCORD_INVITE", "") or ""
    local displayName = (scriptName ~= "" and scriptName ~= "mainbf") and scriptName or "Luaprotect"

    -- [6] GUI Root Discovery, Cleanup & Safe-Area / Keyboard Helpers

    local function getGuiParent()
        local parentObj = nil
        if gethui then
            pcall(function()
                local hui = gethui()
                if hui and hui.FindFirstChild then
                    parentObj = hui
                end
            end)
        end
        if not parentObj then
            pcall(function()
                if CoreGui and CoreGui.FindFirstChild then
                    parentObj = CoreGui
                end
            end)
        end
        if not parentObj then
            pcall(function()
                if localPlayer and localPlayer.FindFirstChild then
                    parentObj = localPlayer:FindFirstChild("PlayerGui") or localPlayer:WaitForChild("PlayerGui", 5)
                end
            end)
        end
        return parentObj or CoreGui
    end
    local function destroyExistingGui(guiName)
        pcall(function()
            local roots = {}
            if CoreGui then
                table.insert(roots, CoreGui)
            end
            if localPlayer then
                local playerGui = localPlayer:FindFirstChild("PlayerGui")
                if playerGui then
                    table.insert(roots, playerGui)
                end
            end
            if gethui then
                pcall(function()
                    local hui = gethui()
                    if hui and hui ~= CoreGui then
                        table.insert(roots, hui)
                    end
                end)
            end
            for idx, root in ipairs(roots) do
                local existing = root:FindFirstChild(guiName)
                while existing do
                    existing:Destroy()
                    existing = root:FindFirstChild(guiName)
                end
            end
        end)
    end
    destroyExistingGui("LuaProtectKeyUI")
    destroyExistingGui("LuaProtectDiscordLink")
    destroyExistingGui("LuaProtectAnnouncementGui")
    destroyExistingGui("LuaProtectConsoleNotifications")
    destroyExistingGui("LuaProtectOwnerChat")
    destroyExistingGui("LuaProtectChatLauncher")
    local function applySafeInsets(screenGui)
        if not screenGui then
            return
        end
        pcall(function()
            if Enum.ScreenInsets and Enum.ScreenInsets.DeviceSafeInsets then
                screenGui.ScreenInsets = Enum.ScreenInsets.DeviceSafeInsets
                screenGui.IgnoreGuiInset = false
            else
                screenGui.IgnoreGuiInset = true
            end
        end)
    end
    local function attachMobileKeyboardLift(cardFrame, textBox, restPos)
        if not cardFrame or not textBox then
            return
        end
        local userInput
        pcall(function()
            userInput = game:GetService("UserInputService")
        end)
        if not userInput or not userInput.TouchEnabled then
            return
        end
        local function computeFocusedPos()
            local viewportHeight = 0
            pcall(function()
                local cam = workspace.CurrentCamera
                if cam then
                    viewportHeight = cam.ViewportSize.Y
                end
            end)
            if viewportHeight <= 0 then
                return UDim2.new(restPos.X.Scale, restPos.X.Offset, 0.32, 0)
            end
            local guiInsetY = 0
            pcall(function()
                guiInsetY = game:GetService("GuiService"):GetGuiInset().Y
            end)
            local cardHeight, anchorY = 0, 0
            pcall(function()
                cardHeight = cardFrame.AbsoluteSize.Y
                anchorY = cardFrame.AnchorPoint.Y
            end)
            local targetY = 0.32 * viewportHeight
            local minY = guiInsetY + 8 + anchorY * cardHeight
            if targetY < minY then
                targetY = minY
            end
            targetY = math.min(targetY, viewportHeight - 8)
            return UDim2.new(restPos.X.Scale, restPos.X.Offset, 0, math.floor(targetY))
        end
        local function tweenCardPos(pos)
            pcall(function()
                TweenService:Create(cardFrame, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { Position = pos }):Play()
            end)
        end
        textBox.Focused:Connect(function()
            tweenCardPos(computeFocusedPos())
        end)
        textBox.FocusLost:Connect(function()
            tweenCardPos(restPos)
        end)
    end

    -- [7] Shared UI State & Remote Storage Client (LuaProtect.Storage)

    local announcementSerial = 0
    local questionHandler = {}
    local pollHandler = {}
    local ownerChat = {
        seen = {},
        open = false,
    }
    local feedbackUI
    local storageClient = {
        pending = {},
        subs = {},
        seq = 0,
    }
    do
        local storageApi = {}
        local function decodeStorageValue(resp)
            if type(resp) ~= "table" or resp.value == nil then
                return nil
            end
            if resp.encoding == "utf8" and type(resp.contentType) == "string" and resp.contentType:find("json", 1, true) then
                local decOk, decoded = pcall(HttpService.JSONDecode, HttpService, resp.value)
                if decOk then
                    return decoded
                end
            end
            return resp.value
        end
        local function storageRpc(req, timeoutSec)
            if not storageClient.send then
                return nil, "not connected", "NOT_CONNECTED"
            end
            storageClient.seq = storageClient.seq + 1
            local reqId = tostring(storageClient.seq)
            req.type = "storage"
            req.id = reqId
            local waiter = { done = false }
            storageClient.pending[reqId] = waiter
            if not pcall(storageClient.send, req) then
                storageClient.pending[reqId] = nil
                return nil, "send failed", "SEND_FAILED"
            end
            local deadline = os.clock() + (timeoutSec or 15)
            while not waiter.done and os.clock() < deadline do
                task.wait(0.03)
            end
            storageClient.pending[reqId] = nil
            if not waiter.done then
                return nil, "timeout", "TIMEOUT"
            end
            local res = waiter.result
            if type(res) ~= "table" or res.ok ~= true then
                return nil, tostring(type(res) == "table" and (res.message or res.error) or "storage error"), type(res) == "table" and res.error or nil
            end
            return res
        end
        local function stripSelf(firstArg, ...)
            if firstArg == storageApi then
                return ...
            end
            return firstArg, ...
        end
        function storageApi.Get(...)
            local keyArg = stripSelf(...)
            local getRes, getErr = storageRpc({ op = "get", key = tostring(keyArg) })
            if not getRes then
                return nil, getErr
            end
            if not getRes.found then
                return nil
            end
            return decodeStorageValue(getRes), {
                version = getRes.version,
                contentType = getRes.contentType,
                expiresAt = getRes.expiresAt,
                encoding = getRes.encoding,
            }
        end
        local playerStorageApi = {}
        local function stripPlayerSelf(firstArg, ...)
            if firstArg == playerStorageApi then
                return ...
            end
            return firstArg, ...
        end
        function playerStorageApi.Get(...)
            local keyArg = stripPlayerSelf(...)
            local getRes, getErr = storageRpc({ op = "player_get", key = tostring(keyArg) })
            if not getRes then
                return nil, getErr
            end
            if not getRes.found then
                return nil
            end
            return decodeStorageValue(getRes), { version = getRes.version, contentType = getRes.contentType, expiresAt = getRes.expiresAt }
        end
        function playerStorageApi.List(...)
            local prefixArg = stripPlayerSelf(...)
            local listRes, listErr = storageRpc({ op = "player_list", prefix = prefixArg and tostring(prefixArg) or "" })
            if not listRes then
                return nil, listErr
            end
            return listRes.items or {}
        end
        storageApi.Player = playerStorageApi
        local saveStorageApi = {}
        local function stripSaveSelf(firstArg, ...)
            if firstArg == saveStorageApi then
                return ...
            end
            return firstArg, ...
        end
        function saveStorageApi.Get(...)
            local saveName = stripSaveSelf(...)
            local getRes, getErr = storageRpc({ op = "save_get", name = tostring(saveName) })
            if not getRes then
                return nil, getErr
            end
            if not getRes.found then
                return nil
            end
            return decodeStorageValue(getRes)
        end
        function saveStorageApi.Set(...)
            local saveName, saveVal = stripSaveSelf(...)
            local saveReq = { op = "save_set", name = tostring(saveName) }
            local valType = type(saveVal)
            if valType == "table" or valType == "number" or valType == "boolean" then
                saveReq.value = jsonEncode(saveVal)
                saveReq.contentType = "application/json"
            else
                saveReq.value = saveVal == nil and "" or tostring(saveVal)
                saveReq.contentType = "text/plain; charset=utf-8"
            end
            local setRes, setErr = storageRpc(saveReq)
            if not setRes then
                return false, setErr
            end
            return true
        end
        function saveStorageApi.Delete(...)
            local saveName = stripSaveSelf(...)
            local delRes, delErr = storageRpc({ op = "save_delete", name = tostring(saveName) })
            if not delRes then
                return false, delErr
            end
            return delRes.deleted == true
        end
        function saveStorageApi.List(...)
            local listRes, listErr = storageRpc({ op = "save_list" })
            if not listRes then
                return nil, listErr
            end
            return listRes.items or {}, { used = listRes.used, limit = listRes.limit }
        end
        storageApi.Save = saveStorageApi
        function storageApi.List(...)
            local prefixArg, cursorArg = stripSelf(...)
            local listRes, listErr = storageRpc({ op = "list", prefix = prefixArg and tostring(prefixArg) or "", cursor = cursorArg })
            if not listRes then
                return nil, listErr
            end
            return listRes.items or {}, listRes.nextCursor
        end
        function storageApi.Subscribe(...)
            local subKey, callback = stripSelf(...)
            subKey = subKey == nil and "" or tostring(subKey)
            if type(callback) ~= "function" then
                return nil, "callback must be a function"
            end
            local listeners = storageClient.subs[subKey]
            if not listeners then
                listeners = {}
                storageClient.subs[subKey] = listeners
                task.spawn(storageRpc, { op = "subscribe", key = subKey })
            end
            table.insert(listeners, callback)
            local connection = { Connected = true }
            function connection.Disconnect()
                if not connection.Connected then
                    return
                end
                connection.Connected = false
                local subList = storageClient.subs[subKey]
                if not subList then
                    return
                end
                for idx = #subList, 1, -1 do
                    if subList[idx] == callback then
                        table.remove(subList, idx)
                    end
                end
                if #subList == 0 then
                    storageClient.subs[subKey] = nil
                    task.spawn(storageRpc, { op = "unsubscribe", key = subKey })
                end
            end
            connection.disconnect = connection.Disconnect
            return connection
        end
        storageClient.dispatch = function(evt)
            local evtKey = tostring(evt.key or "")
            local evtVal = decodeStorageValue(evt)
            if evt.valueOmitted and evt.op == "set" then
                local fetchRes = storageRpc({ op = "get", key = evtKey })
                if fetchRes and fetchRes.found then
                    evtVal = decodeStorageValue(fetchRes)
                end
            end
            local changeObj = {
                key = evtKey,
                op = evt.op,
                value = evtVal,
                version = evt.version,
                expiresAt = evt.expiresAt,
            }
            for pattern, callbacks in pairs(storageClient.subs) do
                local matches = evt.op == "clear" or evtKey == pattern or ((pattern == "" or pattern:sub(-1) == "/") and evtKey:sub(1, #pattern) == pattern)
                if matches then
                    for idx, cb in ipairs(callbacks) do
                        task.spawn(cb, changeObj)
                    end
                end
            end
        end
        storageClient.resubscribe = function()
            task.wait(2 + math.random() * 10)
            for subPattern in pairs(storageClient.subs) do
                local subRes = storageRpc({ op = "subscribe", key = subPattern })
                if not subRes then
                    task.wait(2 + math.random() * 4)
                    storageRpc({ op = "subscribe", key = subPattern })
                end
            end
        end
        storageClient.expose = function()
            pcall(function()
                for idx, envTable in ipairs({ (getgenv and getgenv()) or false, shared or false, _G or false }) do
                    if type(envTable) == "table" then
                        envTable.LuaProtect = type(envTable.LuaProtect) == "table" and envTable.LuaProtect or {}
                        envTable.LuaProtect.Storage = storageApi
                        if feedbackUI then
                            envTable.LuaProtect.Feedback = feedbackUI
                        end
                    end
                end
            end)
        end
    end
    local showAnnouncement = function(unusedTitle, messageText, durationSec, colorHex, senderName, isVerified, canAsk, broadcastId, pollData)
        durationSec = tonumber(durationSec) or 8
        questionHandler.onResult = nil
        pollHandler.onResult = nil
        announcementSerial = announcementSerial + 1
        local currentSerial = announcementSerial
        task.spawn(function()
            local guiParent = getGuiParent()
            if not guiParent then
                return
            end
            destroyExistingGui("LuaProtectAnnouncementGui")
            local announceGui = Instance.new("ScreenGui")
            announceGui.Name = "LuaProtectAnnouncementGui"
            announceGui.ResetOnSpawn = false
            applySafeInsets(announceGui)
            announceGui.DisplayOrder = 50
            pcall(function()
                if syn and syn.protect_gui then
                    syn.protect_gui(announceGui)
                elseif protect_gui then
                    protect_gui(announceGui)
                end
            end)
            announceGui.Parent = guiParent
            local fadeContainer = announceGui
            local hasCanvasGroup = pcall(function()
                local canvasGroup = Instance.new("CanvasGroup")
                canvasGroup.Name = "AnnouncementFade"
                canvasGroup.BackgroundTransparency = 1
                canvasGroup.Size = UDim2.new(1, 0, 1, 0)
                canvasGroup.GroupTransparency = 1
                canvasGroup.Parent = announceGui
                fadeContainer = canvasGroup
            end)
            hasCanvasGroup = hasCanvasGroup and fadeContainer ~= announceGui
            local function fadeOverlay(targetTrans, fadeDur)
                if hasCanvasGroup then
                    TweenService:Create(fadeContainer, TweenInfo.new(fadeDur, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { GroupTransparency = targetTrans }):Play()
                end
            end
            local accentRgb = Color3.fromRGB(240, 65, 65)
            if type(colorHex) == "string" and #colorHex >= 6 then
                local cleanHex = colorHex:gsub("#", "")
                local rVal = tonumber(cleanHex:sub(1, 2), 16)
                local gVal = tonumber(cleanHex:sub(3, 4), 16)
                local bVal = tonumber(cleanHex:sub(5, 6), 16)
                if rVal and gVal and bVal then
                    accentRgb = Color3.fromRGB(rVal, gVal, bVal)
                end
            end
            local cardBg = Color3.fromRGB(20, 20, 25)
            local optionBg = Color3.fromRGB(33, 33, 40)
            local optionHoverBg = Color3.fromRGB(45, 45, 54)
            local mutedColor = Color3.fromRGB(150, 150, 162)
            local lightTextColor = Color3.fromRGB(244, 244, 248)
            local errorColor = Color3.fromRGB(248, 113, 113)
            local function addCorner(target, radius)
                local corner = Instance.new("UICorner")
                corner.CornerRadius = UDim.new(0, radius)
                corner.Parent = target
                return corner
            end
            local function addStroke(target, strokeColor, strokeTrans)
                local stroke = Instance.new("UIStroke")
                stroke.Color = strokeColor
                stroke.Thickness = 1
                stroke.Transparency = strokeTrans
                stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
                stroke.Parent = target
                return stroke
            end
            local function addSizeConstraint(target, maxWidth)
                local constraint = Instance.new("UISizeConstraint")
                constraint.MaxSize = Vector2.new(maxWidth, 2000)
                constraint.MinSize = Vector2.new(220, 0)
                constraint.Parent = target
                return constraint
            end
            local function playTween(target, dur, style, dir, props)
                local tween = TweenService:Create(target, TweenInfo.new(dur, style, dir), props)
                tween:Play()
                return tween
            end
            local function getServerTimeMs()
                local timeOk, serverSec = pcall(workspace.GetServerTimeNow, workspace)
                if timeOk and type(serverSec) == "number" and serverSec > 0 then
                    return serverSec * 1000
                end
                return DateTime.now().UnixTimestampMillis
            end
            local function closeAnnouncement()
                announcementSerial = announcementSerial + 1
                fadeOverlay(1, 0.25)
                task.delay(0.26, function()
                    if announceGui then
                        announceGui:Destroy()
                    end
                end)
            end
            local bannerFrame = Instance.new("Frame")
            bannerFrame.Name = "AnnouncementCard"
            bannerFrame.AnchorPoint = Vector2.new(0.5, 0)
            bannerFrame.Position = UDim2.new(0.5, 0, 0, -100)
            bannerFrame.Size = UDim2.new(1, 0, 0, 44)
            bannerFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
            bannerFrame.BackgroundTransparency = 0
            bannerFrame.BorderSizePixel = 0
            bannerFrame.Parent = fadeContainer
            local bannerGradient = Instance.new("UIGradient")
            bannerGradient.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1),
                NumberSequenceKeypoint.new(0.25, 0.4),
                NumberSequenceKeypoint.new(0.75, 0.4),
                NumberSequenceKeypoint.new(1, 1),
            })
            bannerGradient.Parent = bannerFrame
            local bannerInner = Instance.new("Frame")
            bannerInner.BackgroundTransparency = 1
            bannerInner.Size = UDim2.new(1, 0, 1, 0)
            bannerInner.Parent = bannerFrame
            local bannerLayout = Instance.new("UIListLayout")
            bannerLayout.FillDirection = Enum.FillDirection.Horizontal
            bannerLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
            bannerLayout.VerticalAlignment = Enum.VerticalAlignment.Center
            bannerLayout.SortOrder = Enum.SortOrder.LayoutOrder
            bannerLayout.Padding = UDim.new(0, 0)
            bannerLayout.Parent = bannerInner
            local senderLabel = Instance.new("TextLabel")
            senderLabel.Name = "NameLabel"
            senderLabel.BackgroundTransparency = 1
            senderLabel.Size = UDim2.new(0, 0, 1, 0)
            senderLabel.AutomaticSize = Enum.AutomaticSize.X
            senderLabel.Font = Enum.Font.GothamMedium
            senderLabel.TextSize = 16
            senderLabel.TextColor3 = accentRgb
            senderLabel.TextXAlignment = Enum.TextXAlignment.Left
            senderLabel.TextYAlignment = Enum.TextYAlignment.Center
            senderLabel.Text = tostring(senderName or "Luaprotect")
            senderLabel.LayoutOrder = 1
            senderLabel.Parent = bannerInner
            local senderStroke = Instance.new("UIStroke")
            senderStroke.Color = Color3.fromRGB(0, 0, 0)
            senderStroke.Thickness = 1
            senderStroke.Parent = senderLabel
            if isVerified then
                local preBadgeSpacer = Instance.new("Frame")
                preBadgeSpacer.Name = "PreBadgeSpacer"
                preBadgeSpacer.BackgroundTransparency = 1
                preBadgeSpacer.Size = UDim2.new(0, 5, 1, 0)
                preBadgeSpacer.LayoutOrder = 2
                preBadgeSpacer.Parent = bannerInner
                local verifiedBadge = Instance.new("ImageLabel")
                verifiedBadge.Name = "VerifiedBadge"
                verifiedBadge.BackgroundTransparency = 1
                verifiedBadge.Size = UDim2.new(0, 20, 0, 20)
                verifiedBadge.Image = "rbxassetid://15859770184"
                verifiedBadge.LayoutOrder = 3
                verifiedBadge.Parent = bannerInner
                local postBadgeSpacer = Instance.new("Frame")
                postBadgeSpacer.Name = "BadgeSpacer"
                postBadgeSpacer.BackgroundTransparency = 1
                postBadgeSpacer.Size = UDim2.new(0, 5, 1, 0)
                postBadgeSpacer.LayoutOrder = 4
                postBadgeSpacer.Parent = bannerInner
            end
            local msgLabel = Instance.new("TextLabel")
            msgLabel.Name = "MessageLabel"
            msgLabel.BackgroundTransparency = 1
            msgLabel.Size = UDim2.new(0, 0, 1, 0)
            msgLabel.AutomaticSize = Enum.AutomaticSize.X
            msgLabel.Font = Enum.Font.GothamMedium
            msgLabel.TextSize = 16
            msgLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
            msgLabel.TextXAlignment = Enum.TextXAlignment.Left
            msgLabel.TextYAlignment = Enum.TextYAlignment.Center
            msgLabel.Text = ": " .. tostring(messageText or "")
            msgLabel.LayoutOrder = 5
            msgLabel.Parent = bannerInner
            local msgStroke = Instance.new("UIStroke")
            msgStroke.Color = Color3.fromRGB(0, 0, 0)
            msgStroke.Thickness = 1
            msgStroke.Parent = msgLabel
            playTween(bannerFrame, 0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out, { Position = UDim2.new(0.5, 0, 0, 60) })
            local askFrame
            local askActive = false
            if canAsk and type(broadcastId) == "string" and broadcastId ~= "" then
                if ownerChat.showLauncher then
                    pcall(ownerChat.showLauncher)
                end
                askFrame = Instance.new("Frame")
                askFrame.Name = "AskFrame"
                askFrame.AnchorPoint = Vector2.new(0.5, 0)
                askFrame.Position = UDim2.new(0.5, 0, 0, -150)
                askFrame.Size = UDim2.new(1, -28, 0, 54)
                askFrame.BackgroundColor3 = cardBg
                askFrame.BackgroundTransparency = 0.05
                askFrame.BorderSizePixel = 0
                askFrame.ClipsDescendants = true
                askFrame.Parent = fadeContainer
                addCorner(askFrame, 12)
                addSizeConstraint(askFrame, 620)
                local chatTitle = Instance.new("TextLabel")
                chatTitle.Name = "ChatLabel"
                chatTitle.BackgroundTransparency = 1
                chatTitle.Position = UDim2.new(0, 16, 0, 8)
                chatTitle.Size = UDim2.new(1, -32, 0, 18)
                chatTitle.Font = Enum.Font.GothamBold
                chatTitle.TextSize = 13
                chatTitle.TextColor3 = lightTextColor
                chatTitle.TextXAlignment = Enum.TextXAlignment.Left
                chatTitle.Text = "Chat with " .. tostring(senderName or "the owner")
                chatTitle.Parent = askFrame
                local chatHint = Instance.new("TextLabel")
                chatHint.Name = "ChatHint"
                chatHint.BackgroundTransparency = 1
                chatHint.Position = UDim2.new(0, 16, 0, 27)
                chatHint.Size = UDim2.new(1, -32, 0, 16)
                chatHint.Font = Enum.Font.GothamMedium
                chatHint.TextSize = 11
                chatHint.TextColor3 = mutedColor
                chatHint.TextXAlignment = Enum.TextXAlignment.Left
                chatHint.Text = "Replies are saved here for 7 days"
                chatHint.Parent = askFrame
                local openChatBtn = Instance.new("TextButton")
                openChatBtn.Name = "OpenChat"
                openChatBtn.BackgroundTransparency = 1
                openChatBtn.Size = UDim2.new(1, 0, 1, 0)
                openChatBtn.Text = ""
                openChatBtn.AutoButtonColor = false
                openChatBtn.Parent = askFrame
                openChatBtn.MouseEnter:Connect(function()
                    playTween(askFrame, 0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, { BackgroundColor3 = cardBg:Lerp(Color3.new(1, 1, 1), 0.06) })
                end)
                openChatBtn.MouseLeave:Connect(function()
                    playTween(askFrame, 0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, { BackgroundColor3 = cardBg })
                end)
                openChatBtn.MouseButton1Click:Connect(function()
                    if ownerChat.openPanel then
                        pcall(ownerChat.openPanel, true)
                    end
                end)
                playTween(askFrame, 0.45, Enum.EasingStyle.Quint, Enum.EasingDirection.Out, { Position = UDim2.new(0.5, 0, 0, 112) })
            end
            local pollFrame, pollButtons, pollStatusLabel, pollClosed, pollSubmitting, pollTimeFill, pollTimeTween
            if type(pollData) == "table" and type(pollData.options) == "table" and type(broadcastId) == "string" and broadcastId ~= "" then
                local optionsList = {}
                for optIdx = 1, math.min(#pollData.options, 6) do
                    local optText = tostring(pollData.options[optIdx] or ""):gsub("^%s+", ""):gsub("%s+$", "")
                    if optText ~= "" then
                        table.insert(optionsList, optText)
                    end
                end
                if #optionsList >= 2 then
                    pollClosed = false
                    pollSubmitting = false
                    pollFrame = Instance.new("Frame")
                    pollFrame.Name = "PollFrame"
                    pollFrame.AnchorPoint = Vector2.new(0.5, 0)
                    pollFrame.Position = UDim2.new(0.5, 0, 0, -180)
                    pollFrame.Size = UDim2.new(1, -28, 0, 0)
                    pollFrame.AutomaticSize = Enum.AutomaticSize.Y
                    pollFrame.BackgroundColor3 = cardBg
                    pollFrame.BackgroundTransparency = 0.05
                    pollFrame.BorderSizePixel = 0
                    pollFrame.ClipsDescendants = true
                    pollFrame.Parent = fadeContainer
                    addCorner(pollFrame, 14)
                    addSizeConstraint(pollFrame, 430)
                    local pollPadding = Instance.new("UIPadding")
                    pollPadding.PaddingTop = UDim.new(0, 14)
                    pollPadding.PaddingBottom = UDim.new(0, 14)
                    pollPadding.PaddingLeft = UDim.new(0, 14)
                    pollPadding.PaddingRight = UDim.new(0, 14)
                    pollPadding.Parent = pollFrame
                    local pollLayout = Instance.new("UIListLayout")
                    pollLayout.FillDirection = Enum.FillDirection.Vertical
                    pollLayout.SortOrder = Enum.SortOrder.LayoutOrder
                    pollLayout.Padding = UDim.new(0, 9)
                    pollLayout.Parent = pollFrame
                    local pollHeader = Instance.new("Frame")
                    pollHeader.Name = "PollHeader"
                    pollHeader.BackgroundTransparency = 1
                    pollHeader.Size = UDim2.new(1, 0, 0, 22)
                    pollHeader.LayoutOrder = 1
                    pollHeader.Parent = pollFrame
                    local pollTag = Instance.new("TextLabel")
                    pollTag.Name = "PollTag"
                    pollTag.BackgroundTransparency = 1
                    pollTag.Size = UDim2.new(0, 0, 1, 0)
                    pollTag.AutomaticSize = Enum.AutomaticSize.X
                    pollTag.Font = Enum.Font.GothamBold
                    pollTag.TextSize = 12
                    pollTag.TextColor3 = accentRgb
                    pollTag.TextXAlignment = Enum.TextXAlignment.Left
                    pollTag.Text = "POLL"
                    pollTag.Parent = pollHeader
                    local pollClock = Instance.new("TextLabel")
                    pollClock.Name = "PollClock"
                    pollClock.BackgroundTransparency = 1
                    pollClock.AnchorPoint = Vector2.new(1, 0.5)
                    pollClock.Position = UDim2.new(1, 0, 0.5, 0)
                    pollClock.Size = UDim2.new(0, 100, 1, 0)
                    pollClock.Font = Enum.Font.GothamMedium
                    pollClock.TextSize = 12
                    pollClock.TextColor3 = mutedColor
                    pollClock.TextXAlignment = Enum.TextXAlignment.Right
                    pollClock.Text = "Vote now"
                    pollClock.Parent = pollHeader
                    local pollQuestion = Instance.new("TextLabel")
                    pollQuestion.Name = "PollQuestion"
                    pollQuestion.BackgroundTransparency = 1
                    pollQuestion.Size = UDim2.new(1, 0, 0, 0)
                    pollQuestion.AutomaticSize = Enum.AutomaticSize.Y
                    pollQuestion.Font = Enum.Font.GothamMedium
                    pollQuestion.TextSize = 15
                    pollQuestion.TextWrapped = true
                    pollQuestion.TextXAlignment = Enum.TextXAlignment.Left
                    pollQuestion.TextColor3 = lightTextColor
                    pollQuestion.Text = tostring(messageText or "")
                    pollQuestion.LayoutOrder = 2
                    pollQuestion.Parent = pollFrame
                    local pollTimeTrack = Instance.new("Frame")
                    pollTimeTrack.Name = "PollTimeTrack"
                    pollTimeTrack.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
                    pollTimeTrack.BackgroundTransparency = 0.92
                    pollTimeTrack.BorderSizePixel = 0
                    pollTimeTrack.Size = UDim2.new(1, 0, 0, 3)
                    pollTimeTrack.LayoutOrder = 3
                    pollTimeTrack.Parent = pollFrame
                    addCorner(pollTimeTrack, 2)
                    pollTimeFill = Instance.new("Frame")
                    pollTimeFill.Name = "PollTimeFill"
                    pollTimeFill.BackgroundColor3 = accentRgb
                    pollTimeFill.BackgroundTransparency = 0.35
                    pollTimeFill.BorderSizePixel = 0
                    pollTimeFill.Size = UDim2.new(1, 0, 1, 0)
                    pollTimeFill.Parent = pollTimeTrack
                    addCorner(pollTimeFill, 2)
                    pollButtons = {}
                    local optionRows = {}
                    for optIndex = 1, #optionsList do
                        local optBtn = Instance.new("TextButton")
                        optBtn.Name = "PollOption" .. tostring(optIndex)
                        optBtn.Size = UDim2.new(1, 0, 0, 40)
                        optBtn.BackgroundColor3 = optionBg
                        optBtn.BackgroundTransparency = 1
                        optBtn.BorderSizePixel = 0
                        optBtn.AutoButtonColor = false
                        optBtn.Text = ""
                        optBtn.LayoutOrder = 4 + optIndex
                        optBtn.Parent = pollFrame
                        addCorner(optBtn, 9)
                        local optStroke = addStroke(optBtn, Color3.fromRGB(255, 255, 255), 0.9)
                        local optFill = Instance.new("Frame")
                        optFill.Name = "Fill"
                        optFill.BackgroundColor3 = accentRgb
                        optFill.BackgroundTransparency = 0.8
                        optFill.BorderSizePixel = 0
                        optFill.Size = UDim2.new(0, 0, 1, 0)
                        optFill.Parent = optBtn
                        addCorner(optFill, 9)
                        local optLabel = Instance.new("TextLabel")
                        optLabel.Name = "Label"
                        optLabel.BackgroundTransparency = 1
                        optLabel.Position = UDim2.new(0, 12, 0, 0)
                        optLabel.Size = UDim2.new(1, -70, 1, 0)
                        optLabel.Font = Enum.Font.GothamMedium
                        optLabel.TextSize = 14
                        optLabel.TextColor3 = lightTextColor
                        optLabel.TextTransparency = 1
                        optLabel.TextXAlignment = Enum.TextXAlignment.Left
                        optLabel.TextTruncate = Enum.TextTruncate.AtEnd
                        optLabel.Text = optionsList[optIndex]
                        optLabel.Parent = optBtn
                        local optCount = Instance.new("TextLabel")
                        optCount.Name = "Count"
                        optCount.AnchorPoint = Vector2.new(1, 0.5)
                        optCount.Position = UDim2.new(1, -12, 0.5, 0)
                        optCount.Size = UDim2.new(0, 54, 1, 0)
                        optCount.BackgroundTransparency = 1
                        optCount.Font = Enum.Font.GothamMedium
                        optCount.TextSize = 12
                        optCount.TextColor3 = mutedColor
                        optCount.TextXAlignment = Enum.TextXAlignment.Right
                        optCount.Text = ""
                        optCount.Parent = optBtn
                        optionRows[optIndex] = { button = optBtn, fill = optFill, label = optLabel, count = optCount, stroke = optStroke }
                        pollButtons[optIndex] = optBtn
                        task.delay(0.05 * optIndex, function()
                            if announcementSerial ~= currentSerial then
                                return
                            end
                            playTween(optBtn, 0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, { BackgroundTransparency = 0 })
                            playTween(optLabel, 0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, { TextTransparency = 0 })
                        end)
                        optBtn.MouseEnter:Connect(function()
                            if pollClosed or pollSubmitting then
                                return
                            end
                            playTween(optBtn, 0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, { BackgroundColor3 = optionHoverBg })
                        end)
                        optBtn.MouseLeave:Connect(function()
                            if pollClosed or pollSubmitting then
                                return
                            end
                            playTween(optBtn, 0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, { BackgroundColor3 = optionBg })
                        end)
                        optBtn.MouseButton1Click:Connect(function()
                            if pollClosed or pollSubmitting then
                                return
                            end
                            pollSubmitting = true
                            pollStatusLabel.Text = "Sending..."
                            pollStatusLabel.TextColor3 = mutedColor
                            for btnIdx = 1, #pollButtons do
                                pollButtons[btnIdx].Active = false
                            end
                            if not pcall(pollHandler.send, broadcastId, optIndex - 1) then
                                pollSubmitting = false
                                pollStatusLabel.Text = "Could not send."
                                pollStatusLabel.TextColor3 = errorColor
                                for btnIdx = 1, #pollButtons do
                                    pollButtons[btnIdx].Active = true
                                end
                            end
                        end)
                    end
                    pollStatusLabel = Instance.new("TextLabel")
                    pollStatusLabel.Name = "PollStatus"
                    pollStatusLabel.BackgroundTransparency = 1
                    pollStatusLabel.Size = UDim2.new(1, 0, 0, 16)
                    pollStatusLabel.Font = Enum.Font.GothamMedium
                    pollStatusLabel.TextSize = 11
                    pollStatusLabel.TextColor3 = mutedColor
                    pollStatusLabel.TextXAlignment = Enum.TextXAlignment.Left
                    pollStatusLabel.Text = "One vote per player"
                    pollStatusLabel.LayoutOrder = 5 + #optionsList
                    pollStatusLabel.Parent = pollFrame
                    local function renderPollResults(chosenOption, counts, totalVotes)
                        totalVotes = tonumber(totalVotes) or 0
                        pollStatusLabel.TextColor3 = mutedColor
                        for rowIdx = 1, #optionRows do
                            local row = optionRows[rowIdx]
                            local votes = 0
                            if type(counts) == "table" then
                                votes = tonumber(counts[rowIdx]) or 0
                            end
                            local pct = 0
                            if totalVotes > 0 then
                                pct = math.floor(votes / totalVotes * 100 + 0.5)
                            end
                            row.button.Active = false
                            row.button.AutoButtonColor = false
                            row.count.Text = totalVotes > 0 and (tostring(votes) .. " \183 " .. tostring(pct) .. "%") or ""
                            if row.pct ~= pct then
                                row.pct = pct
                                playTween(row.fill, 0.5, Enum.EasingStyle.Quint, Enum.EasingDirection.Out, { Size = UDim2.new(pct / 100, 0, 1, 0) })
                            end
                            if rowIdx - 1 == chosenOption then
                                row.button.BackgroundColor3 = accentRgb
                                row.button.BackgroundTransparency = 0.68
                                row.stroke.Transparency = 0.25
                                row.label.TextColor3 = Color3.fromRGB(255, 255, 255)
                                row.count.TextColor3 = Color3.fromRGB(255, 255, 255)
                            else
                                row.stroke.Transparency = 0.75
                                row.label.TextColor3 = mutedColor
                                row.count.TextColor3 = mutedColor
                            end
                        end
                        pollStatusLabel.Text = totalVotes > 0 and (tostring(totalVotes) .. (totalVotes == 1 and " vote" or " votes")) or "Vote counted"
                    end
                    pollHandler.onResult = function(voteOk, voteMsg, selectedOpt, voteCounts, voteTotal)
                        if announcementSerial ~= currentSerial or not pollFrame or not pollFrame.Parent then
                            return
                        end
                        pollSubmitting = false
                        if voteOk or type(voteCounts) == "table" then
                            pollClosed = true
                            if pollTimeTween then
                                pollTimeTween:Cancel()
                                pollTimeTween = nil
                            end
                            renderPollResults(tonumber(selectedOpt) or -1, voteCounts, voteTotal)
                            if not voteOk and voteMsg then
                                pollStatusLabel.Text = tostring(voteMsg)
                            end
                            task.delay(5, function()
                                if announcementSerial ~= currentSerial or not pollFrame or not pollFrame.Parent then
                                    return
                                end
                                closeAnnouncement()
                            end)
                        else
                            pollStatusLabel.Text = tostring(voteMsg or "Could not vote.")
                            pollStatusLabel.TextColor3 = errorColor
                            for btnIdx = 1, #pollButtons do
                                pollButtons[btnIdx].Active = true
                            end
                        end
                    end
                    local untilMs = type(pollData) == "table" and tonumber(pollData["until"]) or 0
                    local nowMs = getServerTimeMs()
                    if not untilMs or untilMs <= 0 then
                        untilMs = nowMs + durationSec * 1000
                    end
                    local remainingSec = math.max(0, (untilMs - nowMs) / 1000)
                    if pollTimeFill then
                        if remainingSec > 0 then
                            pollTimeTween = TweenService:Create(pollTimeFill, TweenInfo.new(remainingSec, Enum.EasingStyle.Linear), { Size = UDim2.new(0, 0, 1, 0) })
                            pollTimeTween:Play()
                        else
                            pollTimeFill.Size = UDim2.new(0, 0, 1, 0)
                        end
                    end
                    task.spawn(function()
                        local lastShownSec = -1
                        while pollFrame and pollFrame.Parent and announcementSerial == currentSerial and not pollClosed do
                            local secsLeft = math.max(0, math.ceil((untilMs - getServerTimeMs()) / 1000))
                            if secsLeft ~= lastShownSec then
                                lastShownSec = secsLeft
                                if secsLeft <= 0 then
                                    if pollTimeTween then
                                        pollTimeTween:Cancel()
                                        pollTimeTween = nil
                                    end
                                    if pollTimeFill then
                                        pollTimeFill.Size = UDim2.new(0, 0, 1, 0)
                                    end
                                    pollClock.Text = "Closed"
                                    for rowIdx = 1, #optionRows do
                                        optionRows[rowIdx].button.Active = false
                                        playTween(optionRows[rowIdx].button, 0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, { BackgroundTransparency = 0.6 })
                                    end
                                    pollStatusLabel.Text = "Voting has closed."
                                    break
                                end
                                pollClock.Text = tostring(secsLeft) .. "s left"
                            end
                            task.wait(1)
                        end
                    end)
                    playTween(pollFrame, 0.45, Enum.EasingStyle.Quint, Enum.EasingDirection.Out, { Position = UDim2.new(0.5, 0, 0, 112) })
                end
            end
            fadeOverlay(0, 0.25)
            task.delay(durationSec, function()
                if announcementSerial ~= currentSerial or not bannerFrame.Parent then
                    return
                end
                local focusWaitElapsed = 0
                while askBox and askBox.Parent --[[ Note: original loader references undefined global 'askBox' ]] and (askBox:IsFocused() or askActive) and focusWaitElapsed < 60 do
                    task.wait(0.5)
                    focusWaitElapsed = focusWaitElapsed + 0.5
                    if announcementSerial ~= currentSerial or not bannerFrame.Parent then
                        return
                    end
                end
                if askFrame then
                    playTween(askFrame, 0.35, Enum.EasingStyle.Quint, Enum.EasingDirection.In, { Position = UDim2.new(0.5, 0, 0, -150) })
                end
                if pollFrame then
                    playTween(pollFrame, 0.35, Enum.EasingStyle.Quint, Enum.EasingDirection.In, { Position = UDim2.new(0.5, 0, 0, -180) })
                end
                local exitTween = playTween(bannerFrame, 0.35, Enum.EasingStyle.Quint, Enum.EasingDirection.In, { Position = UDim2.new(0.5, 0, 0, -100) })
                fadeOverlay(1, 0.3)
                exitTween.Completed:Connect(function()
                    if announcementSerial == currentSerial and announceGui then
                        announceGui:Destroy()
                    end
                end)
            end)
        end)
    end

    -- [9] Theme Resolution & Support / Owner Chat Panel

    local parseHexColor = function(hexStr, fallbackColor)
        hexStr = tostring(hexStr or ""):gsub("#", "")
        if #hexStr ~= 6 or not hexStr:match("^%x+$") then
            return fallbackColor
        end
        return Color3.fromRGB(tonumber(hexStr:sub(1, 2), 16), tonumber(hexStr:sub(3, 4), 16), tonumber(hexStr:sub(5, 6), 16))
    end
    local themeBg = parseHexColor((runnerConfig.THEME_BG ~= nil and runnerConfig.THEME_BG ~= "") and runnerConfig.THEME_BG or "", Color3.fromRGB(20, 20, 20))
    local showKeyPrompt = ((runnerConfig.RUNNER_KEY_PROMPT ~= nil and runnerConfig.RUNNER_KEY_PROMPT ~= "") and runnerConfig.RUNNER_KEY_PROMPT or "0") == "1"
    local themeText = parseHexColor((runnerConfig.THEME_TEXT ~= nil and runnerConfig.THEME_TEXT ~= "") and runnerConfig.THEME_TEXT or "", Color3.fromRGB(255, 255, 255))
    local themeAccent = parseHexColor((runnerConfig.THEME_ACCENT ~= nil and runnerConfig.THEME_ACCENT ~= "") and runnerConfig.THEME_ACCENT or "", nil)
    local themeMuted = themeText:Lerp(themeBg, 0.4)
    local themeBorder = Color3.fromRGB(45, 45, 45)
    local themeInputBg = themeBg:Lerp(themeText, 0.08)
    local headerFont = Enum.Font.RobotoMono
    local bodyFont = Enum.Font.RobotoMono
    pcall(function()
        if not Enum.Font.RobotoMono then
            headerFont = Enum.Font.Code
            bodyFont = Enum.Font.Code
        end
    end)
    local function renderCloseCross(btn)
        btn.Text = ""
        for idx, angle in ipairs({ 45, -45 }) do
            local bar = Instance.new("Frame")
            bar.AnchorPoint = Vector2.new(0.5, 0.5)
            bar.Position = UDim2.new(0.5, 0, 0.5, 0)
            bar.Size = UDim2.new(0, 12, 0, 2)
            bar.Rotation = angle
            bar.BackgroundColor3 = btn.TextColor3
            bar.BorderSizePixel = 0
            bar.Parent = btn
        end
    end
    local accentColor = themeAccent or Color3.fromRGB(168, 85, 247)
    local function ensureChatPanel()
        if ownerChat.panel and ownerChat.panel.Parent then
            return ownerChat.panel
        end
        local guiParent = getGuiParent()
        if not guiParent then
            return nil
        end
        destroyExistingGui("LuaProtectOwnerChat")
        local panelBg = themeBg
        local inputBg = themeInputBg
        local mutedText = themeMuted
        local primaryText = themeText
        local dangerColor = Color3.fromRGB(248, 113, 113)
        local function addChatCorner(target, radius)
            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(0, radius)
            corner.Parent = target
            return corner
        end
        local function tweenChat(target, dur, style, dir, props)
            local tween = TweenService:Create(target, TweenInfo.new(dur, style, dir), props)
            tween:Play()
            return tween
        end
        local viewportSize = Vector2.new(1280, 720)
        pcall(function()
            local cam = workspace.CurrentCamera
            if cam and cam.ViewportSize then
                viewportSize = cam.ViewportSize
            end
        end)
        local panelWidth = math.clamp(viewportSize.X - 28, 240, 352)
        local panelHeight = math.clamp(viewportSize.Y - 80, 300, 456)
        local chatGui = Instance.new("ScreenGui")
        chatGui.Name = "LuaProtectOwnerChat"
        chatGui.ResetOnSpawn = false
        applySafeInsets(chatGui)
        chatGui.DisplayOrder = 45
        pcall(function()
            if syn and syn.protect_gui then
                syn.protect_gui(chatGui)
            elseif protect_gui then
                protect_gui(chatGui)
            end
        end)
        chatGui.Parent = guiParent
        local panel = Instance.new("Frame")
        panel.Name = "Panel"
        panel.AnchorPoint = Vector2.new(1, 1)
        panel.Position = UDim2.new(1, -14, 1, -14)
        panel.Size = UDim2.new(0, panelWidth, 0, panelHeight)
        panel.BackgroundColor3 = panelBg
        panel.BackgroundTransparency = 0.03
        panel.BorderSizePixel = 0
        panel.Visible = false
        panel.Parent = chatGui
        addChatCorner(panel, 3)
        local panelStroke = Instance.new("UIStroke")
        panelStroke.Color = themeBorder
        panelStroke.Thickness = 1
        panelStroke.Transparency = 0
        panelStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        panelStroke.Parent = panel
        local header = Instance.new("Frame")
        header.Name = "Header"
        header.BackgroundTransparency = 1
        header.Size = UDim2.new(1, 0, 0, 54)
        header.Parent = panel
        local titleLabel = Instance.new("TextLabel")
        titleLabel.Name = "Title"
        titleLabel.Position = UDim2.new(0, 14, 0, 10)
        titleLabel.Size = UDim2.new(1, -60, 0, 18)
        titleLabel.BackgroundTransparency = 1
        titleLabel.Font = headerFont
        titleLabel.TextSize = 15
        titleLabel.TextColor3 = primaryText
        titleLabel.TextXAlignment = Enum.TextXAlignment.Left
        titleLabel.TextTruncate = Enum.TextTruncate.AtEnd
        titleLabel.Text = tostring(displayName or "LuaProtect")
        titleLabel.Parent = header
        local subtitleLabel = Instance.new("TextLabel")
        subtitleLabel.Name = "Subtitle"
        subtitleLabel.Position = UDim2.new(0, 14, 0, 29)
        subtitleLabel.Size = UDim2.new(1, -60, 0, 16)
        subtitleLabel.BackgroundTransparency = 1
        subtitleLabel.Font = bodyFont
        subtitleLabel.TextSize = 11
        subtitleLabel.TextColor3 = mutedText
        subtitleLabel.TextXAlignment = Enum.TextXAlignment.Left
        subtitleLabel.Text = "Replies are saved - chats delete after 7 days"
        subtitleLabel.Parent = header
        local closeBtn = Instance.new("TextButton")
        closeBtn.Name = "Close"
        closeBtn.AnchorPoint = Vector2.new(1, 0)
        closeBtn.Position = UDim2.new(1, -12, 0, 11)
        closeBtn.Size = UDim2.new(0, 34, 0, 34)
        closeBtn.BackgroundTransparency = 1
        closeBtn.Font = headerFont
        closeBtn.TextSize = 16
        closeBtn.TextColor3 = mutedText
        closeBtn.Text = "\21"
        closeBtn.Parent = header
        renderCloseCross(closeBtn)
        closeBtn.MouseButton1Click:Connect(function()
            pcall(function()
                ownerChat.close()
            end)
        end)
        local divider = Instance.new("Frame")
        divider.Position = UDim2.new(0, 0, 0, 54)
        divider.Size = UDim2.new(1, 0, 0, 1)
        divider.BackgroundColor3 = themeBorder
        divider.BorderSizePixel = 0
        divider.Parent = panel
        local scroller = Instance.new("ScrollingFrame")
        scroller.Name = "Messages"
        scroller.Position = UDim2.new(0, 0, 0, 55)
        scroller.Size = UDim2.new(1, 0, 1, -55 - 74)
        scroller.BackgroundTransparency = 1
        scroller.BorderSizePixel = 0
        scroller.CanvasSize = UDim2.new(0, 0, 0, 0)
        scroller.AutomaticCanvasSize = Enum.AutomaticSize.Y
        scroller.ScrollBarThickness = 6
        scroller.ScrollBarImageColor3 = themeBorder
        scroller.ScrollBarImageTransparency = 0.2
        scroller.ScrollingDirection = Enum.ScrollingDirection.Y
        scroller.Parent = panel
        local msgPadding = Instance.new("UIPadding")
        msgPadding.PaddingTop = UDim.new(0, 10)
        msgPadding.PaddingBottom = UDim.new(0, 10)
        msgPadding.PaddingLeft = UDim.new(0, 14)
        msgPadding.PaddingRight = UDim.new(0, 14)
        msgPadding.Parent = scroller
        local msgLayout = Instance.new("UIListLayout")
        msgLayout.FillDirection = Enum.FillDirection.Vertical
        msgLayout.SortOrder = Enum.SortOrder.LayoutOrder
        msgLayout.Padding = UDim.new(0, 7)
        msgLayout.Parent = scroller
        local emptyLabel = Instance.new("TextLabel")
        emptyLabel.Name = "Empty"
        emptyLabel.BackgroundTransparency = 1
        emptyLabel.Size = UDim2.new(1, 0, 0, 56)
        emptyLabel.Font = bodyFont
        emptyLabel.TextSize = 12
        emptyLabel.TextWrapped = true
        emptyLabel.TextColor3 = mutedText
        emptyLabel.Text = "No messages yet. Say hi and the owner will see it here."
        emptyLabel.LayoutOrder = 0
        emptyLabel.Parent = scroller
        local statusLabel = Instance.new("TextLabel")
        statusLabel.Name = "Status"
        statusLabel.Position = UDim2.new(0, 14, 1, -70)
        statusLabel.Size = UDim2.new(1, -28, 0, 14)
        statusLabel.BackgroundTransparency = 1
        statusLabel.Font = bodyFont
        statusLabel.TextSize = 11
        statusLabel.TextColor3 = mutedText
        statusLabel.TextXAlignment = Enum.TextXAlignment.Left
        statusLabel.TextTruncate = Enum.TextTruncate.AtEnd
        statusLabel.Text = ""
        statusLabel.Parent = panel
        local composer = Instance.new("Frame")
        composer.Name = "Composer"
        composer.Position = UDim2.new(0, 0, 1, -54)
        composer.Size = UDim2.new(1, 0, 0, 54)
        composer.BackgroundTransparency = 1
        composer.Parent = panel
        local inputBox = Instance.new("TextBox")
        inputBox.Name = "Input"
        inputBox.Position = UDim2.new(0, 12, 0, 8)
        inputBox.Size = UDim2.new(1, -84, 0, 40)
        inputBox.BackgroundColor3 = inputBg
        inputBox.BorderSizePixel = 0
        inputBox.Font = bodyFont
        inputBox.TextSize = 13
        inputBox.TextColor3 = primaryText
        inputBox.PlaceholderColor3 = mutedText
        inputBox.PlaceholderText = "Write a message..."
        inputBox.Text = ""
        inputBox.ClearTextOnFocus = false
        inputBox.TextXAlignment = Enum.TextXAlignment.Left
        inputBox.TextTruncate = Enum.TextTruncate.AtEnd
        inputBox.Parent = composer
        addChatCorner(inputBox, 3)
        local inputPadding = Instance.new("UIPadding")
        inputPadding.PaddingLeft = UDim.new(0, 10)
        inputPadding.Parent = inputBox
        local sendBtn = Instance.new("TextButton")
        sendBtn.Name = "Send"
        sendBtn.AnchorPoint = Vector2.new(1, 0)
        sendBtn.Position = UDim2.new(1, -12, 0, 8)
        sendBtn.Size = UDim2.new(0, 58, 0, 40)
        sendBtn.BackgroundColor3 = accentColor
        sendBtn.BorderSizePixel = 0
        sendBtn.AutoButtonColor = false
        sendBtn.Font = headerFont
        sendBtn.TextSize = 12
        sendBtn.TextColor3 = Color3.new(1, 1, 1)
        sendBtn.Text = "Send"
        sendBtn.Parent = composer
        addChatCorner(sendBtn, 3)
        sendBtn.MouseEnter:Connect(function()
            tweenChat(sendBtn, 0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, { BackgroundColor3 = accentColor:Lerp(Color3.new(1, 1, 1), 0.14) })
        end)
        sendBtn.MouseLeave:Connect(function()
            tweenChat(sendBtn, 0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out, { BackgroundColor3 = accentColor })
        end)
        local function submitChatMsg()
            local trimmedText = tostring(inputBox.Text or ""):gsub("^%s+", ""):gsub("%s+$", "")
            if trimmedText == "" then
                return
            end
            if not ownerChat.send then
                statusLabel.TextColor3 = dangerColor
                statusLabel.Text = "Not connected yet, try again in a moment."
                return
            end
            inputBox.Text = ""
            statusLabel.TextColor3 = mutedText
            statusLabel.Text = "Sending..."
            pcall(ownerChat.send, trimmedText)
        end
        sendBtn.MouseButton1Click:Connect(submitChatMsg)
        inputBox.FocusLost:Connect(function(enterPressed)
            if enterPressed then
                submitChatMsg()
            end
        end)
        attachMobileKeyboardLift(panel, inputBox, UDim2.new(1, -14, 1, -14))
        ownerChat.gui = chatGui
        ownerChat.panel = panel
        ownerChat.scroller = scroller
        ownerChat.layout = msgLayout
        ownerChat.empty = emptyLabel
        ownerChat.input = inputBox
        ownerChat.status = statusLabel
        ownerChat.colors = {
            panel = panelBg,
            option = inputBg,
            muted = mutedText,
            white = primaryText,
            danger = dangerColor,
        }
        return panel
    end
    local function appendChatMessage(sender, body, unusedTimestamp, msgId)
        if not (ownerChat.scroller and ownerChat.scroller.Parent) then
            return
        end
        if msgId and ownerChat.seen[msgId] then
            return
        end
        if msgId then
            ownerChat.seen[msgId] = true
        end
        if ownerChat.empty then
            ownerChat.empty.Visible = false
        end
        local colors = ownerChat.colors or {}
        local isOwner = sender == "owner"
        local rowFrame = Instance.new("Frame")
        rowFrame.Name = isOwner and "OwnerMessage" or "PlayerMessage"
        rowFrame.BackgroundTransparency = 1
        rowFrame.Size = UDim2.new(1, 0, 0, 0)
        rowFrame.AutomaticSize = Enum.AutomaticSize.Y
        rowFrame.LayoutOrder = ownerChat.messageSerial or 0
        ownerChat.messageSerial = (ownerChat.messageSerial or 0) + 1
        rowFrame.Parent = ownerChat.scroller
        local rowLayout = Instance.new("UIListLayout")
        rowLayout.FillDirection = Enum.FillDirection.Horizontal
        rowLayout.HorizontalAlignment = isOwner and Enum.HorizontalAlignment.Left or Enum.HorizontalAlignment.Right
        rowLayout.SortOrder = Enum.SortOrder.LayoutOrder
        rowLayout.Parent = rowFrame
        local bubble = Instance.new("TextLabel")
        bubble.BackgroundColor3 = isOwner and (colors.option or Color3.fromRGB(33, 33, 40)) or accentColor
        bubble.BorderSizePixel = 0
        bubble.Size = UDim2.new(0, 0, 0, 0)
        bubble.AutomaticSize = Enum.AutomaticSize.XY
        bubble.Font = bodyFont
        bubble.TextSize = 13
        bubble.TextWrapped = true
        bubble.TextColor3 = isOwner and (colors.white or Color3.fromRGB(255, 255, 255)) or Color3.new(1, 1, 1)
        bubble.TextXAlignment = Enum.TextXAlignment.Left
        bubble.TextYAlignment = Enum.TextYAlignment.Top
        bubble.Text = tostring(body or "")
        bubble.Parent = rowFrame
        local bubbleConstraint = Instance.new("UISizeConstraint")
        bubbleConstraint.MaxSize = Vector2.new(236, 2000)
        bubbleConstraint.Parent = bubble
        local bubbleCorner = Instance.new("UICorner")
        bubbleCorner.CornerRadius = UDim.new(0, 3)
        bubbleCorner.Parent = bubble
        local bubblePadding = Instance.new("UIPadding")
        bubblePadding.PaddingTop = UDim.new(0, 8)
        bubblePadding.PaddingBottom = UDim.new(0, 8)
        bubblePadding.PaddingLeft = UDim.new(0, 10)
        bubblePadding.PaddingRight = UDim.new(0, 10)
        bubblePadding.Parent = bubble
        return bubble
    end
    ownerChat.scrollToBottom = function()
        task.defer(function()
            if not (ownerChat.scroller and ownerChat.layout) then
                return
            end
            pcall(function()
                ownerChat.scroller.CanvasPosition = Vector2.new(0, math.max(0, ownerChat.layout.AbsoluteContentSize.Y - ownerChat.scroller.AbsoluteSize.Y))
            end)
        end)
    end
    ownerChat.hideLauncherDot = function()
        if ownerChat.launcherDot then
            ownerChat.launcherDot.Visible = false
        end
    end
    ownerChat.showLauncher = function()
        if ownerChat.launcher and ownerChat.launcher.Parent then
            return
        end
        local guiParent = getGuiParent()
        if not guiParent then
            return
        end
        destroyExistingGui("LuaProtectChatLauncher")
        local launcherGui = Instance.new("ScreenGui")
        launcherGui.Name = "LuaProtectChatLauncher"
        launcherGui.ResetOnSpawn = false
        applySafeInsets(launcherGui)
        launcherGui.DisplayOrder = 44
        pcall(function()
            if syn and syn.protect_gui then
                syn.protect_gui(launcherGui)
            elseif protect_gui then
                protect_gui(launcherGui)
            end
        end)
        launcherGui.Parent = guiParent
        local launcherBtn = Instance.new("TextButton")
        launcherBtn.Name = "Launcher"
        launcherBtn.AnchorPoint = Vector2.new(1, 1)
        launcherBtn.Position = UDim2.new(1, -14, 1, -14)
        launcherBtn.Size = UDim2.new(0, 116, 0, 40)
        launcherBtn.BackgroundColor3 = themeBg
        launcherBtn.BackgroundTransparency = 0.03
        launcherBtn.BorderSizePixel = 0
        launcherBtn.AutoButtonColor = false
        launcherBtn.Font = headerFont
        launcherBtn.TextSize = 12
        launcherBtn.TextColor3 = themeText
        launcherBtn.Text = "Support chat"
        launcherBtn.Parent = launcherGui
        local btnCorner = Instance.new("UICorner")
        btnCorner.CornerRadius = UDim.new(0, 3)
        btnCorner.Parent = launcherBtn
        local btnStroke = Instance.new("UIStroke")
        btnStroke.Color = themeBorder
        btnStroke.Thickness = 1
        btnStroke.Transparency = 0
        btnStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        btnStroke.Parent = launcherBtn
        local unreadDot = Instance.new("Frame")
        unreadDot.Name = "Unread"
        unreadDot.AnchorPoint = Vector2.new(1, 0)
        unreadDot.Position = UDim2.new(1, -3, 0, -1)
        unreadDot.Size = UDim2.new(0, 9, 0, 9)
        unreadDot.BackgroundColor3 = accentColor
        unreadDot.BorderSizePixel = 0
        unreadDot.Visible = false
        unreadDot.Parent = launcherBtn
        local dotCorner = Instance.new("UICorner")
        dotCorner.CornerRadius = UDim.new(1, 0)
        dotCorner.Parent = unreadDot
        launcherBtn.MouseButton1Click:Connect(function()
            pcall(function()
                ownerChat.openPanel(true)
            end)
        end)
        ownerChat.launcher = launcherGui
        ownerChat.launcherDot = unreadDot
    end
    ownerChat.resetMessages = function()
        ownerChat.seen = {}
        if ownerChat.scroller then
            for idx, child in ipairs(ownerChat.scroller:GetChildren()) do
                if child:IsA("Frame") then
                    child:Destroy()
                end
            end
        end
        if ownerChat.empty then
            ownerChat.empty.Visible = true
        end
    end
    ownerChat.renderHistory = function(messages)
        ownerChat.resetMessages()
        if type(messages) == "table" then
            for idx, msgItem in ipairs(messages) do
                if type(msgItem) == "table" then
                    appendChatMessage(msgItem.from or msgItem.sender, msgItem.body, msgItem.at or msgItem.createdAt, msgItem.id)
                end
            end
        end
        ownerChat.scrollToBottom()
    end
    ownerChat.onOwnerMessage = function(msgData)
        if ownerChat.showLauncher then
            pcall(ownerChat.showLauncher)
        end
        if not ownerChat.open then
            pcall(function()
                ownerChat.openPanel(false)
            end)
        end
        appendChatMessage("owner", msgData.body, msgData.at, msgData.id)
        if not ownerChat.open then
            if ownerChat.launcherDot then
                ownerChat.launcherDot.Visible = true
            end
        else
            ownerChat.hideLauncherDot()
            ownerChat.scrollToBottom()
        end
    end
    ownerChat.onSendResult = function(sendOk, errMsg, sentMsg)
        if sendOk then
            appendChatMessage("player", sentMsg.body, sentMsg.at, sentMsg.id)
            if ownerChat.status then
                ownerChat.status.TextColor3 = ownerChat.colors and ownerChat.colors.muted or Color3.fromRGB(150, 150, 162)
                ownerChat.status.Text = ""
            end
            ownerChat.scrollToBottom()
        elseif ownerChat.status then
            ownerChat.status.TextColor3 = ownerChat.colors and ownerChat.colors.danger or Color3.fromRGB(248, 113, 113)
            ownerChat.status.Text = tostring(errMsg or "Could not send your message.")
        end
    end
    ownerChat.close = function()
        ownerChat.open = false
        if ownerChat.input then
            pcall(function()
                ownerChat.input:ReleaseFocus()
            end)
        end
        if ownerChat.panel then
            ownerChat.panel.Visible = false
        end
    end
    feedbackUI = {}
    function feedbackUI.close()

        -- [10] Script Feedback / Star Rating Modal (LuaProtect.Feedback)

        local gui = feedbackUI.gui
        local reviewCard = gui and gui:FindFirstChild("ReviewCard")
        feedbackUI.gui = nil
        feedbackUI.hint = nil
        feedbackUI.sendBtn = nil
        feedbackUI.comment = nil
        feedbackUI.stars = {}
        feedbackUI.callback = nil
        feedbackUI.busy = false
        feedbackUI.isOpen = false
        if not gui then
            return
        end
        task.spawn(function()
            pcall(function()
                local closeTween = TweenInfo.new(0.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In)
                local backdrop = gui:FindFirstChild("Backdrop")
                if reviewCard then
                    TweenService:Create(reviewCard, closeTween, { BackgroundTransparency = 1, Position = UDim2.new(0.5, 0, 0.5, 16) }):Play()
                end
                if backdrop then
                    TweenService:Create(backdrop, closeTween, { BackgroundTransparency = 1 }):Play()
                end
                for idx, desc in ipairs(gui:GetDescendants()) do
                    if desc:IsA("TextLabel") or desc:IsA("TextButton") or desc:IsA("TextBox") then
                        TweenService:Create(desc, closeTween, { TextTransparency = 1 }):Play()
                    elseif desc:IsA("ImageLabel") then
                        TweenService:Create(desc, closeTween, { ImageTransparency = 1 }):Play()
                    elseif desc:IsA("UIStroke") then
                        TweenService:Create(desc, closeTween, { Transparency = 1 }):Play()
                    elseif desc:IsA("Frame") then
                        TweenService:Create(desc, closeTween, { BackgroundTransparency = 1 }):Play()
                    end
                end
            end)
            task.wait(0.22)
            pcall(function()
                gui:Destroy()
            end)
        end)
    end
    function feedbackUI.onResult(result)
        if type(result) ~= "table" then
            return
        end
        feedbackUI.busy = false
        local isOk = result.ok == true
        if isOk then
            if feedbackUI.sendBtn then
                feedbackUI.sendBtn.Text = "Sent"
            end
            if feedbackUI.hint then
                feedbackUI.hint.Text = "Thanks! Your review was saved."
            end
            task.delay(1.4, function()
                pcall(feedbackUI.close)
            end)
        else
            if feedbackUI.sendBtn then
                feedbackUI.sendBtn.Text = "Send review"
            end
            if feedbackUI.hint then
                feedbackUI.hint.Text = tostring(result.message or "Could not send your review.")
            end
        end
        local cb = feedbackUI.callback
        feedbackUI.callback = nil
        if cb then
            pcall(cb, isOk, result)
        end
    end
    function feedbackUI.onOfferResult(offerResult)
        local queuedOpts = feedbackUI.queued
        feedbackUI.queued = nil
        if type(offerResult) ~= "table" or offerResult.allowed ~= true then
            feedbackUI.offerDenied = true
            feedbackUI.offerMessage = type(offerResult) == "table" and offerResult.message or nil
            return
        end
        feedbackUI.offerDenied = false
        if queuedOpts then
            pcall(feedbackUI.show, queuedOpts, true)
        end
    end
    function feedbackUI.show(opts, skipOfferCheck)
        opts = type(opts) == "table" and opts or {}
        if not skipOfferCheck and feedbackUI.requestOffer then
            if feedbackUI.offerDenied then
                return false, feedbackUI.offerMessage
            end
            if feedbackUI.queued then
                return true
            end
            feedbackUI.queued = opts
            local reqOk = pcall(feedbackUI.requestOffer)
            if not reqOk then
                feedbackUI.queued = nil
            else
                task.delay(6, function()
                    if feedbackUI.queued == opts then
                        feedbackUI.queued = nil
                        pcall(feedbackUI.show, opts, true)
                    end
                end)
                return true
            end
        end
        local guiParent = getGuiParent()
        if not guiParent then
            return false, "no GUI available"
        end
        if feedbackUI.isOpen then
            pcall(feedbackUI.close)
        end
        destroyExistingGui("LuaProtectFeedback")
        local accent = themeAccent or Color3.fromRGB(168, 85, 247)
        local feedbackGui = Instance.new("ScreenGui")
        feedbackGui.Name = "LuaProtectFeedback"
        feedbackGui.ResetOnSpawn = false
        feedbackGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        applySafeInsets(feedbackGui)
        feedbackGui.DisplayOrder = 35
        pcall(function()
            if syn and syn.protect_gui then
                syn.protect_gui(feedbackGui)
            elseif protect_gui then
                protect_gui(feedbackGui)
            end
        end)
        local parentOk = pcall(function()
            feedbackGui.Parent = guiParent
        end)
        if not parentOk or not feedbackGui.Parent then
            pcall(function()
                feedbackGui.Parent = (localPlayer and (localPlayer:FindFirstChild("PlayerGui") or localPlayer:WaitForChild("PlayerGui", 5))) or CoreGui
            end)
        end
        local backdrop = Instance.new("TextButton")
        backdrop.Name = "Backdrop"
        backdrop.Size = UDim2.new(1, 0, 1, 0)
        backdrop.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        backdrop.BackgroundTransparency = 1
        backdrop.BorderSizePixel = 0
        backdrop.Text = ""
        backdrop.AutoButtonColor = false
        backdrop.Parent = feedbackGui
        local card = Instance.new("Frame")
        card.Name = "ReviewCard"
        card.AnchorPoint = Vector2.new(0.5, 0.5)
        card.Position = UDim2.new(0.5, 0, 0.5, 16)
        card.Size = UDim2.new(1, -24, 0, 0)
        card.AutomaticSize = Enum.AutomaticSize.Y
        card.BackgroundColor3 = themeBg
        card.BackgroundTransparency = 1
        card.BorderSizePixel = 0
        card.Parent = feedbackGui
        Instance.new("UICorner", card).CornerRadius = UDim.new(0, 3)
        local sizeConstraint = Instance.new("UISizeConstraint")
        sizeConstraint.MaxSize = Vector2.new(440, 600)
        sizeConstraint.Parent = card
        local cardStroke = Instance.new("UIStroke")
        cardStroke.Color = Color3.fromRGB(45, 45, 45)
        cardStroke.Transparency = 1
        cardStroke.Parent = card
        local cardPadding = Instance.new("UIPadding")
        cardPadding.PaddingTop, cardPadding.PaddingBottom = UDim.new(0, 22), UDim.new(0, 22)
        cardPadding.PaddingLeft, cardPadding.PaddingRight = UDim.new(0, 22), UDim.new(0, 22)
        cardPadding.Parent = card
        local cardLayout = Instance.new("UIListLayout")
        cardLayout.FillDirection = Enum.FillDirection.Vertical
        cardLayout.SortOrder = Enum.SortOrder.LayoutOrder
        cardLayout.Padding = UDim.new(0, 14)
        cardLayout.Parent = card
        local headerFrame = Instance.new("Frame")
        headerFrame.Size = UDim2.new(1, 0, 0, 36)
        headerFrame.BackgroundTransparency = 1
        headerFrame.LayoutOrder = 1
        headerFrame.Parent = card
        local iconBox = Instance.new("Frame")
        iconBox.Size = UDim2.new(0, 36, 0, 36)
        iconBox.BackgroundColor3 = accent
        iconBox.BackgroundTransparency = 0.86
        iconBox.BorderSizePixel = 0
        iconBox.Parent = headerFrame
        Instance.new("UICorner", iconBox).CornerRadius = UDim.new(0, 3)
        local iconImg = Instance.new("ImageLabel")
        iconImg.Size = UDim2.new(0, 22, 0, 22)
        iconImg.AnchorPoint = Vector2.new(0.5, 0.5)
        iconImg.Position = UDim2.new(0.5, 0, 0.5, 0)
        iconImg.BackgroundTransparency = 1
        iconImg.Image = "rbxassetid://10709752996"
        iconImg.ImageColor3 = accent
        iconImg.Parent = iconBox
        local titleLabel = Instance.new("TextLabel")
        titleLabel.Position = UDim2.new(0, 48, 0, 0)
        titleLabel.Size = UDim2.new(1, -84, 1, 0)
        titleLabel.BackgroundTransparency = 1
        titleLabel.Font = headerFont
        titleLabel.TextSize = 20
        titleLabel.TextColor3 = themeText
        titleLabel.TextXAlignment = Enum.TextXAlignment.Left
        titleLabel.TextTruncate = Enum.TextTruncate.AtEnd
        titleLabel.Text = tostring(opts.title or ((scriptName ~= "" and scriptName) or "Rate this script"))
        titleLabel.Parent = headerFrame
        local closeBtn = Instance.new("TextButton")
        closeBtn.AnchorPoint = Vector2.new(1, 0.5)
        closeBtn.Position = UDim2.new(1, 0, 0.5, 0)
        closeBtn.Size = UDim2.new(0, 36, 0, 36)
        closeBtn.BackgroundTransparency = 1
        closeBtn.Font = headerFont
        closeBtn.TextSize = 16
        closeBtn.TextColor3 = themeMuted
        closeBtn.Text = "\21"
        closeBtn.Parent = headerFrame
        renderCloseCross(closeBtn)
        local msgLabel = Instance.new("TextLabel")
        msgLabel.Size = UDim2.new(1, 0, 0, 0)
        msgLabel.AutomaticSize = Enum.AutomaticSize.Y
        msgLabel.BackgroundTransparency = 1
        msgLabel.Font = bodyFont
        msgLabel.TextSize = 15
        msgLabel.TextColor3 = themeMuted
        msgLabel.TextWrapped = true
        msgLabel.TextXAlignment = Enum.TextXAlignment.Left
        msgLabel.Text = tostring(opts.message or "Tap a star, then send. Only the developer sees your review.")
        msgLabel.LayoutOrder = 2
        msgLabel.Parent = card
        feedbackUI.gui = feedbackGui
        feedbackUI.stars = {}
        feedbackUI.rating = 0
        feedbackUI.busy = false
        feedbackUI.isOpen = true
        local starsFrame = Instance.new("Frame")
        starsFrame.Name = "Stars"
        starsFrame.Size = UDim2.new(1, 0, 0, 52)
        starsFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        starsFrame.BackgroundTransparency = 0.96
        starsFrame.BorderSizePixel = 0
        starsFrame.LayoutOrder = 3
        starsFrame.Parent = card
        Instance.new("UICorner", starsFrame).CornerRadius = UDim.new(0, 3)
        local starsLayout = Instance.new("UIListLayout")
        starsLayout.FillDirection = Enum.FillDirection.Horizontal
        starsLayout.SortOrder = Enum.SortOrder.LayoutOrder
        starsLayout.Padding = UDim.new(0, 8)
        starsLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
        starsLayout.VerticalAlignment = Enum.VerticalAlignment.Center
        starsLayout.Parent = starsFrame
        local function updateStarHighlight(hoverRating)
            local activeStars = hoverRating or feedbackUI.rating
            for idx, starBtn in ipairs(feedbackUI.stars) do
                starBtn.TextColor3 = idx <= activeStars and themeText or themeMuted
            end
        end
        for starIndex = 1, 5 do
            local starBtn = Instance.new("TextButton")
            starBtn.Name = "Star" .. starIndex
            starBtn.Size = UDim2.new(0, 34, 0, 34)
            starBtn.BackgroundTransparency = 1
            starBtn.AutoButtonColor = false
            starBtn.Font = Enum.Font.GothamBold
            starBtn.TextSize = 24
            starBtn.TextColor3 = themeMuted
            starBtn.Text = "u{2605}" -- Note: obfuscator stripped leading backslash from "\u{2605}" star glyph
            starBtn.LayoutOrder = starIndex
            starBtn.Parent = starsFrame
            table.insert(feedbackUI.stars, starBtn)
            starBtn.MouseEnter:Connect(function()
                updateStarHighlight(starIndex)
            end)
            starBtn.MouseLeave:Connect(function()
                updateStarHighlight()
            end)
            starBtn.MouseButton1Click:Connect(function()
                feedbackUI.rating = starIndex
                updateStarHighlight()
                if feedbackUI.hint then
                    feedbackUI.hint.Text = ""
                end
            end)
        end
        local commentFrame = Instance.new("Frame")
        commentFrame.Name = "CommentBox"
        commentFrame.Size = UDim2.new(1, 0, 0, 88)
        commentFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        commentFrame.BackgroundTransparency = 0.96
        commentFrame.BorderSizePixel = 0
        commentFrame.LayoutOrder = 4
        commentFrame.Parent = card
        Instance.new("UICorner", commentFrame).CornerRadius = UDim.new(0, 3)
        local commentBox = Instance.new("TextBox")
        commentBox.Position = UDim2.new(0, 16, 0, 12)
        commentBox.Size = UDim2.new(1, -32, 1, -24)
        commentBox.BackgroundTransparency = 1
        commentBox.Font = bodyFont
        commentBox.TextSize = 15
        commentBox.TextColor3 = themeText
        commentBox.TextXAlignment = Enum.TextXAlignment.Left
        commentBox.TextYAlignment = Enum.TextYAlignment.Top
        commentBox.MultiLine = true
        commentBox.TextWrapped = true
        commentBox.PlaceholderText = tostring(opts.placeholder or "Anything to add? (optional)")
        commentBox.PlaceholderColor3 = themeMuted
        commentBox.Text = ""
        commentBox.ClearTextOnFocus = false
        commentBox.Parent = commentFrame
        feedbackUI.comment = commentBox
        local sendBtn = Instance.new("TextButton")
        sendBtn.Name = "Send"
        sendBtn.Size = UDim2.new(1, 0, 0, 44)
        sendBtn.BackgroundColor3 = accent
        sendBtn.AutoButtonColor = true
        sendBtn.Font = headerFont
        sendBtn.TextSize = 15
        sendBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        sendBtn.Text = "Send review"
        sendBtn.LayoutOrder = 5
        sendBtn.Parent = card
        Instance.new("UICorner", sendBtn).CornerRadius = UDim.new(0, 3)
        feedbackUI.sendBtn = sendBtn
        local skipBtn = Instance.new("TextButton")
        skipBtn.Name = "Skip"
        skipBtn.Size = UDim2.new(1, 0, 0, 44)
        skipBtn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        skipBtn.BackgroundTransparency = 0.94
        skipBtn.BorderSizePixel = 0
        skipBtn.AutoButtonColor = true
        skipBtn.Font = headerFont
        skipBtn.TextSize = 14
        skipBtn.TextColor3 = themeText
        skipBtn.Text = "Maybe later"
        skipBtn.LayoutOrder = 6
        skipBtn.Parent = card
        Instance.new("UICorner", skipBtn).CornerRadius = UDim.new(0, 3)
        local skipStroke = Instance.new("UIStroke")
        skipStroke.Color = Color3.fromRGB(55, 55, 55)
        skipStroke.Transparency = 0.5
        skipStroke.Parent = skipBtn
        local hintLabel = Instance.new("TextLabel")
        hintLabel.Size = UDim2.new(1, 0, 0, 18)
        hintLabel.BackgroundTransparency = 1
        hintLabel.Font = bodyFont
        hintLabel.TextSize = 13
        hintLabel.TextColor3 = themeMuted
        hintLabel.TextXAlignment = Enum.TextXAlignment.Left
        hintLabel.Text = ""
        hintLabel.LayoutOrder = 7
        hintLabel.Parent = card
        feedbackUI.hint = hintLabel
        skipBtn.MouseButton1Click:Connect(function()
            pcall(feedbackUI.close)
        end)
        closeBtn.MouseButton1Click:Connect(function()
            pcall(feedbackUI.close)
        end)
        backdrop.MouseButton1Click:Connect(function()
            pcall(feedbackUI.close)
        end)
        attachMobileKeyboardLift(card, commentBox, UDim2.new(0.5, 0, 0.5, 0))
        feedbackUI.callback = type(opts.callback) == "function" and opts.callback or nil
        local curSerial = (feedbackUI.serial or 0) + 1
        feedbackUI.serial = curSerial
        sendBtn.MouseButton1Click:Connect(function()
            if feedbackUI.busy then
                return
            end
            if feedbackUI.rating < 1 then
                hintLabel.Text = "Pick a star rating first."
                return
            end
            if not feedbackUI.send then
                hintLabel.Text = "You are not connected right now."
                return
            end
            feedbackUI.busy = true
            sendBtn.Text = "..."
            hintLabel.Text = ""
            local sendOk = pcall(feedbackUI.send, feedbackUI.rating, commentBox.Text)
            if not sendOk then
                feedbackUI.busy = false
                sendBtn.Text = "Send review"
                hintLabel.Text = "Could not send that. Try again."
                return
            end
            task.delay(12, function()
                if feedbackUI.busy and feedbackUI.serial == curSerial then
                    feedbackUI.busy = false
                    if feedbackUI.sendBtn then
                        feedbackUI.sendBtn.Text = "Send review"
                    end
                    if feedbackUI.hint then
                        feedbackUI.hint.Text = "No answer from the server. Try again."
                    end
                end
            end)
        end)
        local openTween = TweenInfo.new(0.25, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
        TweenService:Create(card, openTween, { BackgroundTransparency = 0.03, Position = UDim2.new(0.5, 0, 0.5, 0) }):Play()
        TweenService:Create(backdrop, openTween, { BackgroundTransparency = 0.45 }):Play()
        TweenService:Create(cardStroke, openTween, { Transparency = 0 }):Play()
        return true
    end
    function feedbackUI.Request(selfOrOpts, opts)
        if selfOrOpts ~= feedbackUI then
            opts = selfOrOpts
        end
        return feedbackUI.show(opts)
    end
    feedbackUI.request = feedbackUI.Request
    feedbackUI.Open = feedbackUI.Request
    ownerChat.openPanel = function(focusInput)
        local panel = ensureChatPanel()
        if not panel then
            return
        end
        ownerChat.open = true
        panel.Visible = true
        panel.BackgroundTransparency = 0.4
        TweenService:Create(panel, TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { BackgroundTransparency = 0.02 }):Play()
        if ownerChat.status then
            ownerChat.status.Text = ""
        end
        ownerChat.hideLauncherDot()
        if not ownerChat.historyRequested and ownerChat.requestHistory then
            ownerChat.historyRequested = true
            pcall(ownerChat.requestHistory)
        end
        if focusInput and ownerChat.input then
            pcall(function()
                ownerChat.input:CaptureFocus()
            end)
        end
        ownerChat.scrollToBottom()
    end

    -- [11] Console Notification Toast System & Logging Helpers

    local MAX_TOASTS = 4
    local TOAST_WIDTH = 340
    local TOAST_UNUSED_HEIGHT = 68
    local TOAST_MAX_CHARS = 1000
    local toastOrder = 0
    local activeToasts = {}
    local recentToastTimes = {}
    local getToastStyle = function(level)
        if level == "error" then
            return {
                title = (displayName ~= "" and displayName ~= "Luaprotect" and displayName) or "LuaProtect Error",
                accent = Color3.fromRGB(239, 68, 68),
                icon = "rbxassetid://10747384394",
                duration = 8,
            }
        elseif level == "warning" then
            return {
                title = (displayName ~= "" and displayName ~= "Luaprotect" and displayName) or "Warning",
                accent = Color3.fromRGB(245, 158, 11),
                icon = "rbxassetid://10709753149",
                duration = 8,
            }
        elseif level == "success" then
            return {
                title = (displayName ~= "" and displayName ~= "Luaprotect" and displayName) or "LuaProtect",
                accent = Color3.fromRGB(16, 185, 129),
                icon = "rbxassetid://10709790644",
                duration = 6,
            }
        end
        return {
            title = (displayName ~= "" and displayName ~= "Luaprotect" and displayName) or "LuaProtect",
            accent = themeAccent or Color3.fromRGB(59, 130, 246),
            icon = "rbxassetid://10709752996",
            duration = 6,
        }
    end
    local sanitizeToastText = function(rawText)
        local cleaned = tostring(rawText or ""):gsub("\r", ""):gsub("^%s+", ""):gsub("%s+$", "")
        if #cleaned > TOAST_MAX_CHARS then
            cleaned = cleaned:sub(1, TOAST_MAX_CHARS - 3) .. "..."
        end
        return cleaned
    end
    local isErrorMessage = function(text)
        local lowerText = string.lower(tostring(text or ""))
        local errorKeywords = {
            "error",
            "failed",
            "failure",
            "could not",
            "cannot",
            "invalid key",
            "banned",
            "refused",
            "rate limited",
            "superseded",
        }
        for idx, kw in ipairs(errorKeywords) do
            if lowerText:find(kw, 1, true) then
                return true
            end
        end
        return false
    end
    local isSuccessMessage = function(text)
        local lowerText = string.lower(tostring(text or ""))
        local successKeywords = { "connected", "authenticated", "success", "securely", "authorized", "loaded" }
        for idx, kw in ipairs(successKeywords) do
            if lowerText:find(kw, 1, true) then
                return true
            end
        end
        return false
    end
    local dismissToast = function(toastEntry, immediate)
        if not toastEntry or toastEntry.removed then
            return
        end
        toastEntry.removed = true
        for idx, item in ipairs(activeToasts) do
            if item == toastEntry then
                table.remove(activeToasts, idx)
                break
            end
        end
        if not toastEntry.card or not toastEntry.card.Parent then
            return
        end
        if immediate then
            toastEntry.card:Destroy()
            return
        end
        local fadeTween = TweenInfo.new(0.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In)
        pcall(function()
            TweenService:Create(toastEntry.card, fadeTween, { BackgroundTransparency = 1, Position = UDim2.new(0, 24, 0, 0) }):Play()
            if toastEntry.stroke then
                TweenService:Create(toastEntry.stroke, fadeTween, { Transparency = 1 }):Play()
            end
            if toastEntry.iconFrame then
                TweenService:Create(toastEntry.iconFrame, fadeTween, { BackgroundTransparency = 1 }):Play()
            end
            if toastEntry.iconImg then
                TweenService:Create(toastEntry.iconImg, fadeTween, { ImageTransparency = 1 }):Play()
            end
            TweenService:Create(toastEntry.title, fadeTween, { TextTransparency = 1 }):Play()
            local msgTween = TweenService:Create(toastEntry.message, fadeTween, { TextTransparency = 1 })
            msgTween:Play()
            msgTween.Completed:Connect(function()
                if toastEntry.card then
                    toastEntry.card:Destroy()
                end
            end)
        end)
    end
    local disableNotifications = (runnerConfig.DISABLE_NOTIFICATIONS ~= nil and tonumber(runnerConfig.DISABLE_NOTIFICATIONS) == 1)
    local showToast = function(level, rawMsg)
        if disableNotifications and level ~= "error" then
            return
        end
        pcall(function()
            local msgText = sanitizeToastText(rawMsg)
            if msgText == "" then
                return
            end
            local nowTick = tick()
            local dedupeKey = tostring(level) .. ":" .. msgText
            if recentToastTimes[dedupeKey] and nowTick - recentToastTimes[dedupeKey] < 1.5 then
                return
            end
            recentToastTimes[dedupeKey] = nowTick
            for seenKey, seenAt in pairs(recentToastTimes) do
                if nowTick - seenAt > 8 then
                    recentToastTimes[seenKey] = nil
                end
            end
            local guiParent = getGuiParent()
            if not guiParent then
                return
            end
            local toastGui = guiParent:FindFirstChild("LuaProtectConsoleNotifications")
            if not toastGui then
                toastGui = Instance.new("ScreenGui")
                toastGui.Name = "LuaProtectConsoleNotifications"
                toastGui.ResetOnSpawn = false
                applySafeInsets(toastGui)
                toastGui.DisplayOrder = 25
                toastGui.Parent = guiParent
            end
            local stackFrame = toastGui:FindFirstChild("NotificationStack")
            if not stackFrame then
                stackFrame = Instance.new("Frame")
                stackFrame.Name = "NotificationStack"
                stackFrame.AnchorPoint = Vector2.new(1, 1)
                stackFrame.Position = UDim2.new(1, -16, 1, -16)
                stackFrame.Size = UDim2.new(0, TOAST_WIDTH, 0, 0)
                stackFrame.AutomaticSize = Enum.AutomaticSize.Y
                stackFrame.Active = false
                stackFrame.BackgroundTransparency = 1
                stackFrame.BorderSizePixel = 0
                stackFrame.Parent = toastGui
                local stackConstraint = Instance.new("UISizeConstraint")
                stackConstraint.MaxSize = Vector2.new(TOAST_WIDTH, 720)
                stackConstraint.MinSize = Vector2.new(0, 0)
                stackConstraint.Parent = stackFrame
                local stackLayout = Instance.new("UIListLayout")
                stackLayout.Name = "StackLayout"
                stackLayout.FillDirection = Enum.FillDirection.Vertical
                stackLayout.HorizontalAlignment = Enum.HorizontalAlignment.Right
                stackLayout.VerticalAlignment = Enum.VerticalAlignment.Bottom
                stackLayout.SortOrder = Enum.SortOrder.LayoutOrder
                stackLayout.Padding = UDim.new(0, 8)
                stackLayout.Parent = stackFrame
            end
            while #activeToasts >= MAX_TOASTS do
                dismissToast(activeToasts[1], true)
            end
            local style = getToastStyle(level)
            toastOrder = toastOrder + 1
            local card = Instance.new("Frame")
            card.Name = "ConsoleToast"
            card.LayoutOrder = toastOrder
            card.Size = UDim2.new(1, 0, 0, 0)
            card.AutomaticSize = Enum.AutomaticSize.Y
            card.BackgroundColor3 = themeBg
            card.BackgroundTransparency = 1
            card.BorderSizePixel = 0
            card.ClipsDescendants = true
            card.Parent = stackFrame
            local cardCorner = Instance.new("UICorner")
            cardCorner.CornerRadius = UDim.new(0, 3)
            cardCorner.Parent = card
            local cardStroke = Instance.new("UIStroke")
            cardStroke.Color = Color3.fromRGB(45, 45, 45)
            cardStroke.Transparency = 1
            cardStroke.Thickness = 1
            cardStroke.Parent = card
            local cardPadding = Instance.new("UIPadding")
            cardPadding.PaddingTop = UDim.new(0, 12)
            cardPadding.PaddingBottom = UDim.new(0, 12)
            cardPadding.PaddingLeft = UDim.new(0, 14)
            cardPadding.PaddingRight = UDim.new(0, 12)
            cardPadding.Parent = card
            local rowFrame = Instance.new("Frame")
            rowFrame.Name = "Row"
            rowFrame.Size = UDim2.new(1, 0, 0, 0)
            rowFrame.AutomaticSize = Enum.AutomaticSize.Y
            rowFrame.BackgroundTransparency = 1
            rowFrame.BorderSizePixel = 0
            rowFrame.Parent = card
            local rowLayout = Instance.new("UIListLayout")
            rowLayout.FillDirection = Enum.FillDirection.Horizontal
            rowLayout.HorizontalAlignment = Enum.HorizontalAlignment.Left
            rowLayout.VerticalAlignment = Enum.VerticalAlignment.Top
            rowLayout.SortOrder = Enum.SortOrder.LayoutOrder
            rowLayout.Padding = UDim.new(0, 10)
            rowLayout.Parent = rowFrame
            local iconFrame = Instance.new("Frame")
            iconFrame.Name = "IconFrame"
            iconFrame.Size = UDim2.new(0, 24, 0, 24)
            iconFrame.BackgroundColor3 = style.accent
            iconFrame.BackgroundTransparency = 1
            iconFrame.BorderSizePixel = 0
            iconFrame.LayoutOrder = 1
            iconFrame.Parent = rowFrame
            local iconCorner = Instance.new("UICorner")
            iconCorner.CornerRadius = UDim.new(0, 3)
            iconCorner.Parent = iconFrame
            local iconImg = Instance.new("ImageLabel")
            iconImg.Name = "Icon"
            iconImg.Size = UDim2.new(0, 16, 0, 16)
            iconImg.AnchorPoint = Vector2.new(0.5, 0.5)
            iconImg.Position = UDim2.new(0.5, 0, 0.5, 0)
            iconImg.BackgroundTransparency = 1
            iconImg.BorderSizePixel = 0
            iconImg.Image = style.icon
            iconImg.ImageColor3 = style.accent
            iconImg.ImageTransparency = 1
            iconImg.Parent = iconFrame
            local contentFrame = Instance.new("Frame")
            contentFrame.Name = "Content"
            contentFrame.Size = UDim2.new(1, -34, 0, 0)
            contentFrame.AutomaticSize = Enum.AutomaticSize.Y
            contentFrame.BackgroundTransparency = 1
            contentFrame.BorderSizePixel = 0
            contentFrame.LayoutOrder = 2
            contentFrame.Parent = rowFrame
            local contentLayout = Instance.new("UIListLayout")
            contentLayout.FillDirection = Enum.FillDirection.Vertical
            contentLayout.HorizontalAlignment = Enum.HorizontalAlignment.Left
            contentLayout.SortOrder = Enum.SortOrder.LayoutOrder
            contentLayout.Padding = UDim.new(0, 2)
            contentLayout.Parent = contentFrame
            local titleLabel = Instance.new("TextLabel")
            titleLabel.Name = "Title"
            titleLabel.Size = UDim2.new(1, 0, 0, 16)
            titleLabel.BackgroundTransparency = 1
            titleLabel.Font = headerFont
            titleLabel.Text = style.title
            titleLabel.TextSize = 13
            titleLabel.TextColor3 = themeText
            titleLabel.TextTransparency = 1
            titleLabel.TextXAlignment = Enum.TextXAlignment.Left
            titleLabel.TextYAlignment = Enum.TextYAlignment.Center
            titleLabel.LayoutOrder = 1
            titleLabel.Parent = contentFrame
            local msgLabel = Instance.new("TextLabel")
            msgLabel.Name = "Message"
            msgLabel.Size = UDim2.new(1, 0, 0, 0)
            msgLabel.AutomaticSize = Enum.AutomaticSize.Y
            msgLabel.BackgroundTransparency = 1
            msgLabel.Font = bodyFont
            msgLabel.Text = msgText
            msgLabel.TextSize = 12
            msgLabel.TextColor3 = themeMuted
            msgLabel.TextTransparency = 1
            msgLabel.TextWrapped = true
            msgLabel.TextTruncate = Enum.TextTruncate.None
            msgLabel.TextXAlignment = Enum.TextXAlignment.Left
            msgLabel.TextYAlignment = Enum.TextYAlignment.Top
            msgLabel.LayoutOrder = 2
            msgLabel.Parent = contentFrame
            local toastObj = {
                card = card,
                stroke = cardStroke,
                iconFrame = iconFrame,
                iconImg = iconImg,
                title = titleLabel,
                message = msgLabel,
                removed = false,
            }
            table.insert(activeToasts, toastObj)
            card.Position = UDim2.new(0, 20, 0, 0)
            local showTween = TweenInfo.new(0.25, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
            TweenService:Create(card, showTween, { BackgroundTransparency = 0.05, Position = UDim2.new(0, 0, 0, 0) }):Play()
            TweenService:Create(cardStroke, showTween, { Transparency = 0 }):Play()
            TweenService:Create(iconFrame, showTween, { BackgroundTransparency = 0.86 }):Play()
            TweenService:Create(iconImg, showTween, { ImageTransparency = 0 }):Play()
            TweenService:Create(titleLabel, showTween, { TextTransparency = 0 }):Play()
            TweenService:Create(msgLabel, showTween, { TextTransparency = 0 }):Play()
            task.delay(style.duration, function()
                dismissToast(toastObj, false)
            end)
        end)
    end
    local function logErrorAndToast(msg, forceError)
        local msgStr = tostring(msg or "")
        warn("[" .. displayName .. "] " .. msgStr)
        local toastLevel = (forceError or isErrorMessage(msgStr)) and "error" or "warning"
        showToast(toastLevel, msgStr)
    end

    -- [12] Discord Account Linking Modal

    local cancellableWait
    local discordLinkState = nil
    local discordAccent = themeAccent or Color3.fromRGB(88, 101, 242)
    local formatSixDigitCode = function(code)
        code = tostring(code or "")
        if #code == 6 then
            return code:sub(1, 3) .. " " .. code:sub(4, 6)
        end
        return code
    end
    local closeDiscordLinkUI = function(linkedSuccess)
        local state = discordLinkState
        if not state then
            return
        end
        discordLinkState = nil
        state.closed = true
        task.spawn(function()
            if linkedSuccess then
                pcall(function()
                    state.title.Text = "Discord linked"
                    state.message.Text = "Starting the script..."
                    state.codeLabel.Text = "Done"
                    state.codeLabel.TextColor3 = Color3.fromRGB(16, 185, 129)
                    state.timer.Text = ""
                end)
                task.wait(1.2)
            end
            pcall(function()
                local closeTween = TweenInfo.new(0.25, Enum.EasingStyle.Quart, Enum.EasingDirection.In)
                local gui = state.gui
                local backdrop = gui and gui:FindFirstChild("Backdrop")
                if backdrop then
                    TweenService:Create(backdrop, closeTween, { BackgroundTransparency = 1 }):Play()
                end
                TweenService:Create(state.card, closeTween, { BackgroundTransparency = 1, Position = UDim2.new(0.5, 0, 0.5, 16) }):Play()
                for idx, desc in ipairs(state.card:GetDescendants()) do
                    if desc:IsA("TextLabel") or desc:IsA("TextButton") or desc:IsA("TextBox") then
                        TweenService:Create(desc, closeTween, { TextTransparency = 1 }):Play()
                        if desc.BackgroundTransparency < 1 then
                            TweenService:Create(desc, closeTween, { BackgroundTransparency = 1 }):Play()
                        end
                    elseif desc:IsA("ImageLabel") or desc:IsA("ImageButton") then
                        TweenService:Create(desc, closeTween, { ImageTransparency = 1 }):Play()
                        if desc.BackgroundTransparency < 1 then
                            TweenService:Create(desc, closeTween, { BackgroundTransparency = 1 }):Play()
                        end
                    elseif desc:IsA("UIStroke") then
                        TweenService:Create(desc, closeTween, { Transparency = 1 }):Play()
                    elseif desc:IsA("Frame") and desc.BackgroundTransparency < 1 then
                        TweenService:Create(desc, closeTween, { BackgroundTransparency = 1 }):Play()
                    end
                end
            end)
            task.wait(0.3)
            pcall(function()
                if state.gui then
                    state.gui:Destroy()
                end
            end)
        end)
    end
    local showDiscordLinkUI = function(linkData, sendEvent)
        local isEnterMode = linkData and linkData.mode == "discord"
        local function refreshCode()
            sendEvent({ event = "link_code_refresh" })
        end
        local codeStr = tostring(linkData and linkData.code or "")
        local expiresAt = os.clock() + (tonumber(linkData and linkData.expiresIn) or 300)
        local serverList = {}
        if linkData and type(linkData.servers) == "table" then
            for idx, srv in ipairs(linkData.servers) do
                table.insert(serverList, tostring(srv))
            end
        end
        if #serverList == 0 and linkData and linkData.server then
            table.insert(serverList, tostring(linkData.server))
        end
        local instructionText
        if #serverList == 1 then
            instructionText = "Use /link with this code in the " .. serverList[1] .. " Discord server."
        elseif #serverList > 1 then
            local lastServer = table.remove(serverList)
            instructionText = "Use /link with this code in any of these Discord servers: " .. table.concat(serverList, ", ") .. " or " .. lastServer .. "."
        else
            instructionText = "Use /link with this code in the script's Discord server."
        end
        if isEnterMode then
            instructionText = instructionText:gsub("^Use /link with this code in", "Run /link in"):gsub("%.$", "") .. ", then enter the code it gives you here."
        end
        if discordLinkState and discordLinkState.card and discordLinkState.card.Parent then
            if discordLinkState.enterMode then
                discordLinkState.message.Text = instructionText
                return
            end
            discordLinkState.code = codeStr
            discordLinkState.expiresAt = expiresAt
            discordLinkState.refreshing = false
            discordLinkState.message.Text = instructionText
            discordLinkState.codeLabel.Text = formatSixDigitCode(codeStr)
            return
        end
        pcall(function()
            local guiParent = getGuiParent()
            if not guiParent then
                return
            end
            destroyExistingGui("LuaProtectDiscordLink")
            local linkGui = Instance.new("ScreenGui")
            linkGui.Name = "LuaProtectDiscordLink"
            linkGui.ResetOnSpawn = false
            applySafeInsets(linkGui)
            linkGui.DisplayOrder = 30
            linkGui.Parent = guiParent
            local backdrop = Instance.new("Frame")
            backdrop.Name = "Backdrop"
            backdrop.Size = UDim2.new(1, 0, 1, 0)
            backdrop.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
            backdrop.BackgroundTransparency = 1
            backdrop.BorderSizePixel = 0
            backdrop.Active = true
            backdrop.Parent = linkGui
            local card = Instance.new("Frame")
            card.Name = "LinkCard"
            card.AnchorPoint = Vector2.new(0.5, 0.5)
            card.Position = UDim2.new(0.5, 0, 0.5, 16)
            card.Size = UDim2.new(1, -24, 0, 0)
            card.AutomaticSize = Enum.AutomaticSize.Y
            card.BackgroundColor3 = themeBg
            card.BackgroundTransparency = 1
            card.BorderSizePixel = 0
            card.Parent = linkGui
            Instance.new("UICorner", card).CornerRadius = UDim.new(0, 3)
            local sizeConstraint = Instance.new("UISizeConstraint")
            sizeConstraint.MaxSize = Vector2.new(440, 600)
            sizeConstraint.Parent = card
            local cardStroke = Instance.new("UIStroke")
            cardStroke.Color = Color3.fromRGB(45, 45, 45)
            cardStroke.Transparency = 1
            cardStroke.Parent = card
            local cardPadding = Instance.new("UIPadding")
            cardPadding.PaddingTop, cardPadding.PaddingBottom = UDim.new(0, 22), UDim.new(0, 22)
            cardPadding.PaddingLeft, cardPadding.PaddingRight = UDim.new(0, 22), UDim.new(0, 22)
            cardPadding.Parent = card
            local cardLayout = Instance.new("UIListLayout")
            cardLayout.FillDirection = Enum.FillDirection.Vertical
            cardLayout.SortOrder = Enum.SortOrder.LayoutOrder
            cardLayout.Padding = UDim.new(0, 14)
            cardLayout.Parent = card
            local headerFrame = Instance.new("Frame")
            headerFrame.Size = UDim2.new(1, 0, 0, 36)
            headerFrame.BackgroundTransparency = 1
            headerFrame.LayoutOrder = 1
            headerFrame.Parent = card
            local iconBox = Instance.new("Frame")
            iconBox.Size = UDim2.new(0, 36, 0, 36)
            iconBox.BackgroundColor3 = discordAccent
            iconBox.BackgroundTransparency = 0.86
            iconBox.BorderSizePixel = 0
            iconBox.Parent = headerFrame
            Instance.new("UICorner", iconBox).CornerRadius = UDim.new(0, 3)
            local iconImg = Instance.new("ImageLabel")
            iconImg.Size = UDim2.new(0, 22, 0, 22)
            iconImg.AnchorPoint = Vector2.new(0.5, 0.5)
            iconImg.Position = UDim2.new(0.5, 0, 0.5, 0)
            iconImg.BackgroundTransparency = 1
            iconImg.Image = "rbxassetid://10709752996"
            iconImg.ImageColor3 = discordAccent
            iconImg.Parent = iconBox
            local titleLabel = Instance.new("TextLabel")
            titleLabel.Position = UDim2.new(0, 48, 0, 0)
            titleLabel.Size = UDim2.new(1, -48, 1, 0)
            titleLabel.BackgroundTransparency = 1
            titleLabel.Font = headerFont
            titleLabel.TextSize = 20
            titleLabel.TextColor3 = themeText
            titleLabel.TextXAlignment = Enum.TextXAlignment.Left
            titleLabel.Text = "Link your Discord to play"
            titleLabel.Parent = headerFrame
            local msgLabel = Instance.new("TextLabel")
            msgLabel.Size = UDim2.new(1, 0, 0, 0)
            msgLabel.AutomaticSize = Enum.AutomaticSize.Y
            msgLabel.BackgroundTransparency = 1
            msgLabel.Font = bodyFont
            msgLabel.TextSize = 15
            msgLabel.TextColor3 = themeMuted
            msgLabel.TextWrapped = true
            msgLabel.TextXAlignment = Enum.TextXAlignment.Left
            msgLabel.Text = instructionText
            msgLabel.LayoutOrder = 2
            msgLabel.Parent = card
            local codeBoxFrame = Instance.new("Frame")
            codeBoxFrame.Size = UDim2.new(1, 0, 0, 64)
            codeBoxFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            codeBoxFrame.BackgroundTransparency = 0.96
            codeBoxFrame.BorderSizePixel = 0
            codeBoxFrame.LayoutOrder = 3
            codeBoxFrame.Parent = card
            Instance.new("UICorner", codeBoxFrame).CornerRadius = UDim.new(0, 3)
            local codeField = Instance.new(isEnterMode and "TextBox" or "TextLabel")
            if isEnterMode then
                codeField.PlaceholderText = "000 000"
                codeField.PlaceholderColor3 = themeMuted
                codeField.ClearTextOnFocus = false
            end
            codeField.Position = UDim2.new(0, 16, 0, 0)
            codeField.Size = UDim2.new(1, -110, 1, 0)
            codeField.BackgroundTransparency = 1
            codeField.Font = Enum.Font.RobotoMono
            codeField.TextSize = 34
            codeField.TextColor3 = themeText
            codeField.TextXAlignment = Enum.TextXAlignment.Left
            codeField.Text = isEnterMode and "" or formatSixDigitCode(codeStr)
            codeField.Parent = codeBoxFrame
            local actionBtn = Instance.new("TextButton")
            actionBtn.AnchorPoint = Vector2.new(1, 0.5)
            actionBtn.Position = UDim2.new(1, -12, 0.5, 0)
            actionBtn.Size = UDim2.new(0, 80, 0, 38)
            actionBtn.BackgroundColor3 = discordAccent
            actionBtn.AutoButtonColor = true
            actionBtn.Font = headerFont
            actionBtn.TextSize = 15
            actionBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
            actionBtn.Text = isEnterMode and "Link" or "Copy"
            actionBtn.Parent = codeBoxFrame
            Instance.new("UICorner", actionBtn).CornerRadius = UDim.new(0, 3)
            local timerLabel = Instance.new("TextLabel")
            timerLabel.Size = UDim2.new(1, 0, 0, 18)
            timerLabel.BackgroundTransparency = 1
            timerLabel.Font = bodyFont
            timerLabel.TextSize = 13
            timerLabel.TextColor3 = themeMuted
            timerLabel.TextXAlignment = Enum.TextXAlignment.Left
            timerLabel.Text = ""
            timerLabel.LayoutOrder = 5
            timerLabel.Parent = card
            local inviteUrl = linkData and linkData.invite and tostring(linkData.invite) or nil
            if inviteUrl and inviteUrl ~= "" then
                local inviteFrame = Instance.new("Frame")
                inviteFrame.Size = UDim2.new(1, 0, 0, 40)
                inviteFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
                inviteFrame.BackgroundTransparency = 0.97
                inviteFrame.BorderSizePixel = 0
                inviteFrame.LayoutOrder = 4
                inviteFrame.Parent = card
                Instance.new("UICorner", inviteFrame).CornerRadius = UDim.new(0, 3)
                local inviteLabel = Instance.new("TextLabel")
                inviteLabel.Position = UDim2.new(0, 14, 0, 0)
                inviteLabel.Size = UDim2.new(1, -110, 1, 0)
                inviteLabel.BackgroundTransparency = 1
                inviteLabel.Font = bodyFont
                inviteLabel.TextSize = 14
                inviteLabel.TextColor3 = themeMuted
                inviteLabel.TextXAlignment = Enum.TextXAlignment.Left
                inviteLabel.TextTruncate = Enum.TextTruncate.AtEnd
                inviteLabel.Text = "Not in the server? " .. inviteUrl:gsub("^https?://", "")
                inviteLabel.Parent = inviteFrame
                local copyInviteBtn = Instance.new("TextButton")
                copyInviteBtn.AnchorPoint = Vector2.new(1, 0.5)
                copyInviteBtn.Position = UDim2.new(1, -8, 0.5, 0)
                copyInviteBtn.Size = UDim2.new(0, 84, 0, 28)
                copyInviteBtn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
                copyInviteBtn.BackgroundTransparency = 0.9
                copyInviteBtn.AutoButtonColor = true
                copyInviteBtn.Font = headerFont
                copyInviteBtn.TextSize = 13
                copyInviteBtn.TextColor3 = themeText
                copyInviteBtn.Text = "Copy invite"
                copyInviteBtn.Parent = inviteFrame
                Instance.new("UICorner", copyInviteBtn).CornerRadius = UDim.new(0, 3)
                copyInviteBtn.MouseButton1Click:Connect(function()
                    local copied = false
                    pcall(function()
                        local clipboardFn = setclipboard or toclipboard or (syn and syn.write_clipboard)
                        if clipboardFn then
                            clipboardFn(inviteUrl)
                            copied = true
                        end
                    end)
                    copyInviteBtn.Text = copied and "Copied" or "Open it"
                    task.delay(1.5, function()
                        if copyInviteBtn.Parent then
                            copyInviteBtn.Text = "Copy invite"
                        end
                    end)
                end)
            end
            discordLinkState = {
                gui = linkGui,
                card = card,
                title = titleLabel,
                message = msgLabel,
                codeLabel = codeField,
                timer = timerLabel,
                code = codeStr,
                expiresAt = expiresAt,
                refreshing = false,
                closed = false,
                enterMode = isEnterMode,
                submitBtn = actionBtn,
            }
            local curState = discordLinkState
            if isEnterMode then
                local function submitCode()
                    local enteredCode = tostring(codeField.Text or ""):gsub("%s+", "")
                    if not enteredCode:match("^%d%d%d%d%d%d$") then
                        timerLabel.Text = "Enter the 6-digit code from /link."
                        return
                    end
                    actionBtn.Text = "..."
                    timerLabel.Text = "Checking the code..."
                    sendEvent({ event = "link_code_submit", code = enteredCode })
                end
                actionBtn.MouseButton1Click:Connect(submitCode)
                codeField.FocusLost:Connect(function(enterPressed)
                    if enterPressed then
                        submitCode()
                    end
                end)
            end
            if not isEnterMode then
                actionBtn.MouseButton1Click:Connect(function()
                    local copied = false
                    pcall(function()
                        local clipboardFn = setclipboard or toclipboard or (syn and syn.write_clipboard)
                        if clipboardFn then
                            clipboardFn(tostring(curState.code))
                            copied = true
                        end
                    end)
                    actionBtn.Text = copied and "Copied" or "Type it"
                    task.delay(1.5, function()
                        if actionBtn.Parent then
                            actionBtn.Text = "Copy"
                        end
                    end)
                end)
            end
            local openTween = TweenInfo.new(0.25, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
            TweenService:Create(card, openTween, { BackgroundTransparency = 0.03, Position = UDim2.new(0.5, 0, 0.5, 0) }):Play()
            TweenService:Create(backdrop, openTween, { BackgroundTransparency = 0.45 }):Play()
            TweenService:Create(cardStroke, openTween, { Transparency = 0 }):Play()
            if not isEnterMode then
                task.spawn(function()
                    while not curState.closed and card.Parent do
                        local secsLeft = math.max(0, math.floor(curState.expiresAt - os.clock()))
                        if secsLeft > 0 then
                            timerLabel.Text = string.format("Code expires in %d:%02d", math.floor(secsLeft / 60), secsLeft % 60)
                        elseif not curState.refreshing then
                            curState.refreshing = true
                            timerLabel.Text = "Code expired - getting a new one..."
                            pcall(refreshCode)
                        end
                        task.wait(1)
                    end
                end)
            end
        end)
    end
    local onDiscordLinkError = function(errText)
        local state = discordLinkState
        if not state or not state.enterMode then
            return
        end
        pcall(function()
            state.timer.Text = tostring(errText or "That code didn't work.")
            if state.submitBtn then
                state.submitBtn.Text = "Link"
            end
        end)
    end
    local function logInfoAndToast(msg)
        local msgStr = tostring(msg or "")
        print("[" .. displayName .. "] " .. msgStr)
        local toastLevel = isSuccessMessage(msgStr) and "success" or "info"
        showToast(toastLevel, msgStr)
    end
    local scriptStartTime = os.clock()
    local function isWithinStartupWindow()
        return (os.clock() - scriptStartTime) < 20
    end
    local function showWarningOrErrorToast(msg)
        local msgStr = tostring(msg or "")
        if msgStr == "" then
            return
        end
        showToast(isErrorMessage(msgStr) and "error" or "warning", msgStr)
    end
    local function logWarn(msg)
        local msgStr = tostring(msg or "")
        if msgStr ~= "" then
            warn("[" .. displayName .. "] " .. msgStr)
        end
    end

    -- [13] Cryptography Primitives (HMAC-SHA256)

    local crypto = {}
    crypto.hmac = function(secretKey, message)
        local band, rshift, lshift, bxor, bnot = bit32.band, bit32.rshift, bit32.lshift, bit32.bxor, bit32.bnot
        local unpackFn = table.unpack or unpack
        local rrotate = bit32.rrotate or function(val, bits) return bxor(rshift(val, bits), lshift(val, 32 - bits)) end
        local function add32(v1, v2, v3, v4, v5)
            return (v1 + v2 + (v3 or 0) + (v4 or 0) + (v5 or 0)) % 4294967296
        end
        local sha256Init = {
            0x6a09e667,
            0xbb67ae85,
            0x3c6ef372,
            0xa54ff53a,
            0x510e527f,
            0x9b05688c,
            0x1f83d9ab,
            0x5be0cd19,
        }
        local sha256K = {
            0x428a2f98,
            0x71374491,
            0xb5c0fbcf,
            0xe9b5dba5,
            0x3956c25b,
            0x59f111f1,
            0x923f82a4,
            0xab1c5ed5,
            0xd807aa98,
            0x12835b01,
            0x243185be,
            0x550c7dc3,
            0x72be5d74,
            0x80deb1fe,
            0x9bdc06a7,
            0xc19bf174,
            0xe49b69c1,
            0xefbe4786,
            0x0fc19dc6,
            0x240ca1cc,
            0x2de92c6f,
            0x4a7484aa,
            0x5cb0a9dc,
            0x76f988da,
            0x983e5152,
            0xa831c66d,
            0xb00327c8,
            0xbf597fc7,
            0xc6e00bf3,
            0xd5a79147,
            0x06ca6351,
            0x14292967,
            0x27b70a85,
            0x2e1b2138,
            0x4d2c6dfc,
            0x53380d13,
            0x650a7354,
            0x766a0abb,
            0x81c2c92e,
            0x92722c85,
            0xa2bfe8a1,
            0xa81a664b,
            0xc24b8b70,
            0xc76c51a3,
            0xd192e819,
            0xd6990624,
            0xf40e3585,
            0x106aa070,
            0x19a4c116,
            0x1e376c08,
            0x2748774c,
            0x34b0bcb5,
            0x391c0cb3,
            0x4ed8aa4a,
            0x5b9cca4f,
            0x682e6ff3,
            0x748f82ee,
            0x78a5636f,
            0x84c87814,
            0x8cc70208,
            0x90befffa,
            0xa4506ceb,
            0xbef9a3f7,
            0xc67178f2,
        }
        local function strToBytes(str)
            local bytes = {}
            for idx = 1, #str do
                bytes[idx] = string.byte(str, idx)
            end
            return bytes
        end
        local function bytesToHex(byteArr)
            local hexParts = {}
            for idx = 1, #byteArr do
                hexParts[idx] = string.format("%02x", byteArr[idx])
            end
            return table.concat(hexParts)
        end
        local function compressBlock(block, hashState)
            local w = {}
            for idx = 1, 16 do
                w[idx] = add32(lshift(block[4 * idx - 3], 24), lshift(block[4 * idx - 2], 16), lshift(block[4 * idx - 1], 8), block[4 * idx])
            end
            for idx = 17, 64 do
                local s0 = bxor(bxor(rrotate(w[idx - 15], 7), rrotate(w[idx - 15], 18)), rshift(w[idx - 15], 3))
                local s1 = bxor(bxor(rrotate(w[idx - 2], 17), rrotate(w[idx - 2], 19)), rshift(w[idx - 2], 10))
                w[idx] = add32(w[idx - 16], s0, w[idx - 7], s1)
            end
            local a, b, c, d, e, f, g, h = hashState[1], hashState[2], hashState[3], hashState[4], hashState[5], hashState[6], hashState[7], hashState[8]
            for roundIdx = 1, 64 do
                local S1 = bxor(bxor(rrotate(e, 6), rrotate(e, 11)), rrotate(e, 25))
                local ch = bxor(band(e, f), band(bnot(e), g))
                local temp1 = add32(h, S1, ch, sha256K[roundIdx], w[roundIdx])
                local S0 = bxor(bxor(rrotate(a, 2), rrotate(a, 13)), rrotate(a, 22))
                local maj = bxor(bxor(band(a, b), band(a, c)), band(b, c))
                local temp2 = add32(S0, maj)
                h = g
                g = f
                f = e
                e = add32(d, temp1)
                d = c
                c = b
                b = a
                a = add32(temp1, temp2)
            end
            hashState[1] = add32(hashState[1], a)
            hashState[2] = add32(hashState[2], b)
            hashState[3] = add32(hashState[3], c)
            hashState[4] = add32(hashState[4], d)
            hashState[5] = add32(hashState[5], e)
            hashState[6] = add32(hashState[6], f)
            hashState[7] = add32(hashState[7], g)
            hashState[8] = add32(hashState[8], h)
        end
        local function sha256Bytes(data)
            local state = { unpackFn(sha256Init) }
            local msgBytes = strToBytes(data)
            local bitLen = #msgBytes * 8
            msgBytes[#msgBytes + 1] = 0x80
            while (#msgBytes % 64) ~= 56 do
                msgBytes[#msgBytes + 1] = 0
            end
            for byteIdx = 7, 0, -1 do
                msgBytes[#msgBytes + 1] = band(rshift(bitLen, byteIdx * 8), 0xFF)
            end
            for blkIdx = 1, #msgBytes / 64 do
                local blk = {}
                for idx = 1, 64 do
                    blk[idx] = msgBytes[(blkIdx - 1) * 64 + idx]
                end
                compressBlock(blk, state)
            end
            local digest = {}
            for idx, word in ipairs(state) do
                for shiftIdx = 3, 0, -1 do
                    digest[#digest + 1] = band(rshift(word, shiftIdx * 8), 0xFF)
                end
            end
            return digest
        end
        local keyBytes = strToBytes(secretKey)
        if #keyBytes > 64 then
            keyBytes = sha256Bytes(secretKey)
        end
        while #keyBytes < 64 do
            keyBytes[#keyBytes + 1] = 0
        end
        local ipad, opad = {}, {}
        for idx = 1, 64 do
            ipad[idx] = bxor(keyBytes[idx], 0x36)
            opad[idx] = bxor(keyBytes[idx], 0x5C)
        end
        local innerChunks = {}
        for idx, byteVal in ipairs(ipad) do
            innerChunks[#innerChunks + 1] = string.char(byteVal)
        end
        for idx, byteVal in ipairs(strToBytes(message)) do
            innerChunks[#innerChunks + 1] = string.char(byteVal)
        end
        local innerDigest = sha256Bytes(table.concat(innerChunks))
        local outerChunks = {}
        for idx, byteVal in ipairs(opad) do
            outerChunks[#outerChunks + 1] = string.char(byteVal)
        end
        for idx, byteVal in ipairs(innerDigest) do
            outerChunks[#outerChunks + 1] = string.char(byteVal)
        end
        return bytesToHex(sha256Bytes(table.concat(outerChunks)))
    end

    -- [14] FastKey Decryptor (Base64, ChaCha20, LZ4 Unpack, PolyHash)

    local workerToken = {}
    local activeWorkersTable = (function()
        local envOk, envTbl = pcall(function() return (getgenv and getgenv()) or shared or _G end)
        if not envOk or type(envTbl) ~= "table" then
            return {}
        end
        if type(envTbl._lp_workers) ~= "table" then
            envTbl._lp_workers = {}
        end
        return envTbl._lp_workers
    end)()
    local function getYieldBudget()
        local now = os.clock()
        activeWorkersTable[workerToken] = now
        local workerCount = 0
        for tok, seenAt in pairs(activeWorkersTable) do
            if now - seenAt > 0.25 then
                activeWorkersTable[tok] = nil
            else
                workerCount = workerCount + 1
            end
        end
        return 0.009 / math.max(1, workerCount)
    end
    local blockDecryptor = {
        sk = nil,
        ct = {},
        HEX = {},
        B64 = {},
    }
    for digit = 0, 9 do
        blockDecryptor.HEX[48 + digit] = digit
    end
    for hexIdx = 0, 5 do
        blockDecryptor.HEX[97 + hexIdx] = 10 + hexIdx
        blockDecryptor.HEX[65 + hexIdx] = 10 + hexIdx
    end
    do
        local b64Alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
        for idx = 1, 64 do
            blockDecryptor.B64[b64Alphabet:byte(idx)] = idx - 1
        end
    end
    blockDecryptor.hexToBytes = function(hexStr)
        local hexMap, bytesOut = blockDecryptor.HEX, {}
        for pos = 1, #hexStr - 1, 2 do
            bytesOut[#bytesOut + 1] = string.char((hexMap[hexStr:byte(pos)] or 0) * 16 + (hexMap[hexStr:byte(pos + 1)] or 0))
        end
        return table.concat(bytesOut)
    end
    blockDecryptor.toHex = function(rawStr)
        local hexParts = {}
        for idx = 1, #rawStr do
            hexParts[idx] = string.format("%02x", rawStr:byte(idx))
        end
        return table.concat(hexParts)
    end
    blockDecryptor.b64decode = function(encodedStr)
        local b64Map = {}
        do
            local alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
            for idx = 1, 64 do
                b64Map[string.byte(alphabet, idx)] = idx - 1
            end
        end
        local unpackFn, charFn, byteFn = table.unpack or unpack, string.char, string.byte
        local band, rshift = bit32.band, bit32.rshift
        local encodedLen, padCount = #encodedStr, 0
        if byteFn(encodedStr, encodedLen) == 61 then
            padCount = padCount + 1
        end
        if byteFn(encodedStr, encodedLen - 1) == 61 then
            padCount = padCount + 1
        end
        local outChunks, chunkCount, pos = {}, 0, 1
        local clockFn, lastYield, waitFn = os.clock, os.clock(), task and task.wait
        while pos <= encodedLen do
            local blockEnd = pos + 4095
            if blockEnd > encodedLen then
                blockEnd = encodedLen
            end
            local bytesChunk = { byteFn(encodedStr, pos, blockEnd) }
            local decodedBytes, outLen = {}, 0
            for idx = 1, #bytesChunk, 4 do
                local val24 = (b64Map[bytesChunk[idx]] or 0) * 262144 + (b64Map[bytesChunk[idx + 1]] or 0) * 4096 + (b64Map[bytesChunk[idx + 2]] or 0) * 64 + (b64Map[bytesChunk[idx + 3]] or 0)
                decodedBytes[outLen + 1] = rshift(val24, 16)
                decodedBytes[outLen + 2] = band(rshift(val24, 8), 255)
                decodedBytes[outLen + 3] = band(val24, 255)
                outLen = outLen + 3
            end
            if blockEnd == encodedLen then
                outLen = outLen - padCount
            end
            chunkCount = chunkCount + 1
            outChunks[chunkCount] = charFn(unpackFn(decodedBytes, 1, outLen))
            pos = blockEnd + 1
            if waitFn and clockFn() - lastYield > getYieldBudget() then
                waitFn()
                lastYield = clockFn()
            end
        end
        return table.concat(outChunks)
    end
    blockDecryptor.chacha = function(keyBytes, nonceBytes, cipherBytes, offset)
        local bxor, lrotate = bit32.bxor, bit32.lrotate
        local charFn, byteFn, subFn, unpackStr, packStr = string.char, string.byte, string.sub, string.unpack, string.pack
        local function readU32LE(buf, pos)
            local b0, b1, b2, b3 = byteFn(buf, pos, pos + 3)
            return b0 + b1 * 256 + b2 * 65536 + b3 * 16777216
        end
        local MOD32 = 4294967296
        local c0, c1, c2, c3 = 0x61707865, 0x3320646e, 0x79622d32, 0x6b206574
        local k0, k1, k2, k3 = readU32LE(keyBytes, 1), readU32LE(keyBytes, 5), readU32LE(keyBytes, 9), readU32LE(keyBytes, 13)
        local k4, k5, k6, k7 = readU32LE(keyBytes, 17), readU32LE(keyBytes, 21), readU32LE(keyBytes, 25), readU32LE(keyBytes, 29)
        local n0, n1, n2 = readU32LE(nonceBytes, 1), readU32LE(nonceBytes, 5), readU32LE(nonceBytes, 9)
        local blockFmt = "<I4I4I4I4I4I4I4I4I4I4I4I4I4I4I4I4"
        local totalLen, cursor = #cipherBytes, offset + 1
        local outChunks, outIdx, counter = {}, 0, 0
        local chachaRounds = 4
        local clockFn, lastYield = os.clock, os.clock()
        while cursor <= totalLen do
            local remain = totalLen - cursor + 1
            local blockBytes
            if remain >= 64 then
                remain = 64
                blockBytes = subFn(cipherBytes, cursor, cursor + 63)
            else
                blockBytes = subFn(cipherBytes, cursor, totalLen) .. string.rep("\0", 64 - remain)
            end
            local w0, w1, w2, w3, w4, w5, w6, w7, w8, w9, w10, w11, w12, w13, w14, w15 = unpackStr(blockFmt, blockBytes)
            local s0, s1, s2, s3 = c0, c1, c2, c3
            local s4, s5, s6, s7 = k0, k1, k2, k3
            local s8, s9, s10, s11 = k4, k5, k6, k7
            local s12, s13, s14, s15 = counter, n0, n1, n2
            for roundIdx = 1, chachaRounds do
                s0 = (s0 + s4) % MOD32
                s12 = lrotate(bxor(s12, s0), 16)
                s8 = (s8 + s12) % MOD32
                s4 = lrotate(bxor(s4, s8), 12)
                s0 = (s0 + s4) % MOD32
                s12 = lrotate(bxor(s12, s0), 8)
                s8 = (s8 + s12) % MOD32
                s4 = lrotate(bxor(s4, s8), 7)
                s1 = (s1 + s5) % MOD32
                s13 = lrotate(bxor(s13, s1), 16)
                s9 = (s9 + s13) % MOD32
                s5 = lrotate(bxor(s5, s9), 12)
                s1 = (s1 + s5) % MOD32
                s13 = lrotate(bxor(s13, s1), 8)
                s9 = (s9 + s13) % MOD32
                s5 = lrotate(bxor(s5, s9), 7)
                s2 = (s2 + s6) % MOD32
                s14 = lrotate(bxor(s14, s2), 16)
                s10 = (s10 + s14) % MOD32
                s6 = lrotate(bxor(s6, s10), 12)
                s2 = (s2 + s6) % MOD32
                s14 = lrotate(bxor(s14, s2), 8)
                s10 = (s10 + s14) % MOD32
                s6 = lrotate(bxor(s6, s10), 7)
                s3 = (s3 + s7) % MOD32
                s15 = lrotate(bxor(s15, s3), 16)
                s11 = (s11 + s15) % MOD32
                s7 = lrotate(bxor(s7, s11), 12)
                s3 = (s3 + s7) % MOD32
                s15 = lrotate(bxor(s15, s3), 8)
                s11 = (s11 + s15) % MOD32
                s7 = lrotate(bxor(s7, s11), 7)
                s0 = (s0 + s5) % MOD32
                s15 = lrotate(bxor(s15, s0), 16)
                s10 = (s10 + s15) % MOD32
                s5 = lrotate(bxor(s5, s10), 12)
                s0 = (s0 + s5) % MOD32
                s15 = lrotate(bxor(s15, s0), 8)
                s10 = (s10 + s15) % MOD32
                s5 = lrotate(bxor(s5, s10), 7)
                s1 = (s1 + s6) % MOD32
                s12 = lrotate(bxor(s12, s1), 16)
                s11 = (s11 + s12) % MOD32
                s6 = lrotate(bxor(s6, s11), 12)
                s1 = (s1 + s6) % MOD32
                s12 = lrotate(bxor(s12, s1), 8)
                s11 = (s11 + s12) % MOD32
                s6 = lrotate(bxor(s6, s11), 7)
                s2 = (s2 + s7) % MOD32
                s13 = lrotate(bxor(s13, s2), 16)
                s8 = (s8 + s13) % MOD32
                s7 = lrotate(bxor(s7, s8), 12)
                s2 = (s2 + s7) % MOD32
                s13 = lrotate(bxor(s13, s2), 8)
                s8 = (s8 + s13) % MOD32
                s7 = lrotate(bxor(s7, s8), 7)
                s3 = (s3 + s4) % MOD32
                s14 = lrotate(bxor(s14, s3), 16)
                s9 = (s9 + s14) % MOD32
                s4 = lrotate(bxor(s4, s9), 12)
                s3 = (s3 + s4) % MOD32
                s14 = lrotate(bxor(s14, s3), 8)
                s9 = (s9 + s14) % MOD32
                s4 = lrotate(bxor(s4, s9), 7)
            end
            local xoredBlock = packStr(blockFmt, bxor(w0, (s0 + c0) % MOD32), bxor(w1, (s1 + c1) % MOD32), bxor(w2, (s2 + c2) % MOD32), bxor(w3, (s3 + c3) % MOD32), bxor(w4, (s4 + k0) % MOD32), bxor(w5, (s5 + k1) % MOD32), bxor(w6, (s6 + k2) % MOD32), bxor(w7, (s7 + k3) % MOD32), bxor(w8, (s8 + k4) % MOD32), bxor(w9, (s9 + k5) % MOD32), bxor(w10, (s10 + k6) % MOD32), bxor(w11, (s11 + k7) % MOD32), bxor(w12, (s12 + counter) % MOD32), bxor(w13, (s13 + n0) % MOD32), bxor(w14, (s14 + n1) % MOD32), bxor(w15, (s15 + n2) % MOD32))
            outIdx = outIdx + 1
            outChunks[outIdx] = remain == 64 and xoredBlock or subFn(xoredBlock, 1, remain)
            cursor = cursor + remain
            counter = counter + 1
            if counter % 16 == 0 and clockFn() - lastYield > getYieldBudget() then
                task.wait()
                lastYield = clockFn()
            end
        end
        return table.concat(outChunks)
    end
    blockDecryptor.unpack = function(packed)
        local byteFn, subFn, charFn = string.byte, string.sub, string.char
        local moveFn, unpackFn = table.move, table.unpack or unpack
        local formatByte = byteFn(packed, 1)
        if formatByte == 0 then
            return subFn(packed, 2)
        end
        if formatByte ~= 1 then
            return nil, "bad format"
        end
        local u0, u1, u2, u3 = byteFn(packed, 2, 5)
        local expectedLen = u0 + u1 * 256 + u2 * 65536 + u3 * 16777216
        local outBuf = table.create and table.create(expectedLen) or {}
        local inLen, inPos, outLen = #packed, 6, 0
        local clockFn, lastYield, opCount = os.clock, os.clock(), 0
        while inPos <= inLen do
            local tokenByte = byteFn(packed, inPos)
            inPos = inPos + 1
            local litLen = (tokenByte - tokenByte % 16) / 16
            if litLen == 15 then
                local extraLit
                repeat
                    extraLit = byteFn(packed, inPos)
                    inPos = inPos + 1
                    litLen = litLen + extraLit
                until extraLit ~= 255
            end
            if litLen > 0 then
                local litPos, litEnd = inPos, inPos + litLen - 1
                while litPos <= litEnd do
                    local chunkEnd = litPos + 3999
                    if chunkEnd > litEnd then
                        chunkEnd = litEnd
                    end
                    moveFn({ byteFn(packed, litPos, chunkEnd) }, 1, chunkEnd - litPos + 1, outLen + 1, outBuf)
                    outLen = outLen + (chunkEnd - litPos + 1)
                    litPos = chunkEnd + 1
                end
                inPos = litEnd + 1
            end
            if inPos > inLen then
                break
            end
            local o0, o1 = byteFn(packed, inPos, inPos + 1)
            inPos = inPos + 2
            local matchOffset = o0 + o1 * 256
            local matchLen = tokenByte % 16
            if matchLen == 15 then
                local extraMatch
                repeat
                    extraMatch = byteFn(packed, inPos)
                    inPos = inPos + 1
                    matchLen = matchLen + extraMatch
                until extraMatch ~= 255
            end
            matchLen = matchLen + 4
            local matchPos = outLen - matchOffset + 1
            if matchOffset == 0 or matchPos < 1 then
                return nil, "bad match"
            end
            if matchOffset >= matchLen then
                moveFn(outBuf, matchPos, matchPos + matchLen - 1, outLen + 1)
            else
                for copyIdx = 0, matchLen - 1 do
                    outBuf[outLen + 1 + copyIdx] = outBuf[matchPos + copyIdx]
                end
            end
            outLen = outLen + matchLen
            opCount = opCount + 1
            if opCount % 32 == 0 and clockFn() - lastYield > getYieldBudget() then
                task.wait()
                lastYield = clockFn()
            end
        end
        if outLen ~= expectedLen then
            return nil, "length mismatch"
        end
        local strParts, partIdx = {}, 0
        for slicePos = 1, outLen, 4000 do
            partIdx = partIdx + 1
            strParts[partIdx] = charFn(unpackFn(outBuf, slicePos, math.min(slicePos + 3999, outLen)))
        end
        return table.concat(strParts)
    end
    blockDecryptor.polyHash = function(inputData, base1, base2, base3, base4)
        local byteFn = string.byte
        local MOD_PRIME = 67108859
        local h1, h2, h3, h4 = 0, 0, 0, 0
        local dataLen = #inputData
        local alignedLen = dataLen - dataLen % 3
        local clockFn, lastYield, waitFn = os.clock, os.clock(), task and task.wait
        for pos = 1, alignedLen, 3 do
            if pos % 24576 == 1 and waitFn and clockFn() - lastYield > getYieldBudget() then
                waitFn()
                lastYield = clockFn()
            end
            local b0, b1, b2 = byteFn(inputData, pos, pos + 2)
            local word24 = b0 * 65536 + b1 * 256 + b2
            h1 = (h1 * base1 + word24) % MOD_PRIME
            h2 = (h2 * base2 + word24) % MOD_PRIME
            h3 = (h3 * base3 + word24) % MOD_PRIME
            h4 = (h4 * base4 + word24) % MOD_PRIME
        end
        local rem = dataLen - alignedLen
        if rem > 0 then
            local tailWord
            if rem == 1 then
                tailWord = byteFn(inputData, alignedLen + 1)
            else
                local b0, b1 = byteFn(inputData, alignedLen + 1, alignedLen + 2)
                tailWord = b0 * 256 + b1
            end
            h1 = (h1 * base1 + tailWord) % MOD_PRIME
            h2 = (h2 * base2 + tailWord) % MOD_PRIME
            h3 = (h3 * base3 + tailWord) % MOD_PRIME
            h4 = (h4 * base4 + tailWord) % MOD_PRIME
        end
        local lenMod = dataLen % MOD_PRIME
        return (h1 * base1 + lenMod) % MOD_PRIME, (h2 * base2 + lenMod) % MOD_PRIME, (h3 * base3 + lenMod) % MOD_PRIME, (h4 * base4 + lenMod) % MOD_PRIME
    end
    blockDecryptor.fullTag = function(sessionKey, blockId, blobBytes)
        local MOD_PRIME = 67108859
        local macHex = crypto.hmac(sessionKey, "fkmk:" .. blockId .. ":" .. #blobBytes .. ":" .. blockDecryptor.toHex(string.sub(blobBytes, 1, 44)))
        local macWords = {}
        for idx = 1, 8 do
            macWords[idx] = tonumber(string.sub(macHex, (idx - 1) * 8 + 1, idx * 8), 16)
        end
        local p1, p2, p3, p4 = blockDecryptor.polyHash(blobBytes, 1 + macWords[1] % (MOD_PRIME - 1), 1 + macWords[2] % (MOD_PRIME - 1), 1 + macWords[3] % (MOD_PRIME - 1), 1 + macWords[4] % (MOD_PRIME - 1))
        return string.format("%07x%07x%07x%07x", (p1 + macWords[5]) % MOD_PRIME, (p2 + macWords[6]) % MOD_PRIME, (p3 + macWords[7]) % MOD_PRIME, (p4 + macWords[8]) % MOD_PRIME)
    end
    blockDecryptor.decrypt = function(blockObj, blockId)
        local key = (type(blockObj) == "table" and type(blockObj.k) == "string" and blockObj.k ~= "") and blockObj.k or blockDecryptor.sk
        if type(key) ~= "string" or key == "" then
            return nil, "no session key"
        end
        if type(blockObj) ~= "table" or type(blockObj.b) ~= "string" or type(blockObj.w) ~= "string" or #blockObj.b < 60 then
            return nil, "bad block"
        end
        local blob = blockDecryptor.b64decode(blockObj.b)
        blockObj.b = nil
        if #blob < 44 then
            return nil, "bad block"
        end
        if type(blockObj.s) ~= "string" or blockDecryptor.fullTag(key, blockId, blob) ~= blockObj.s then
            markCheckpoint("blob MAC FAILED " .. tostring(blockId))
            return nil, "blob MAC failed"
        end
        markCheckpoint("blob MAC ok " .. tostring(blockId))
        local keyMask = blockDecryptor.hexToBytes(crypto.hmac(key, "fkwrap:" .. blockId))
        local wrappedKey = blockDecryptor.hexToBytes(blockObj.w)
        if #keyMask ~= 32 or #wrappedKey ~= 32 then
            return nil, "bad key"
        end
        local unwrappedParts = {}
        for idx = 1, 32 do
            unwrappedParts[idx] = string.char(bit32.bxor(wrappedKey:byte(idx), keyMask:byte(idx)))
        end
        local dataKey = table.concat(unwrappedParts)
        local dataKeyHex = blockDecryptor.toHex(dataKey)
        local nonce = blob:sub(33, 44)
        local cipherLen = #blob - 44
        local lenLE = string.char(cipherLen % 256, math.floor(cipherLen / 256) % 256, math.floor(cipherLen / 65536) % 256, math.floor(cipherLen / 16777216) % 256)
        if crypto.hmac(dataKeyHex, "lpfk4" .. nonce .. lenLE .. blob:sub(45, 44 + 8192)) ~= blockDecryptor.toHex(blob:sub(1, 32)) then
            return nil, "integrity check failed"
        end
        local plainPacked = blockDecryptor.chacha(dataKey, nonce, blob, 44)
        blob = nil
        return blockDecryptor.unpack(plainPacked)
    end
    blockDecryptor.get = function(blockId)
        local waited = 0
        while not blockDecryptor.ct[blockId] and waited < 60 do
            task.wait(0.1)
            waited = waited + 0.1
        end
        local blockObj = blockDecryptor.ct[blockId]
        if type(blockObj) ~= "table" then
            return nil
        end
        if blockId == "fk_main" then
            blockDecryptor.ct[blockId] = nil
        end
        markCheckpoint("preparing script")
        local decStart = os.clock()
        local decrypted, decErr = blockDecryptor.decrypt(blockObj, blockId)
        decryptMetrics.ms = decryptMetrics.ms + (os.clock() - decStart) * 1000
        markCheckpoint("script prepared")
        if not decrypted then
            logErrorAndToast("Encrypted script could not be unlocked (" .. tostring(decErr) .. ")")
        end
        return decrypted
    end
    pcall(function()
        if getgenv then
            getgenv().__LP_FK = blockDecryptor.get
        end
    end)
    pcall(function()
        if _G then
            _G.__LP_FK = blockDecryptor.get
        end
    end)
    markCheckpoint("loader started")
    local hexXorDecrypt = function(hexCipher, keyStr)
        local hexLookup = {}
        for digit = 0, 9 do
            hexLookup[48 + digit] = digit
        end
        for hexIdx = 0, 5 do
            hexLookup[97 + hexIdx] = 10 + hexIdx
            hexLookup[65 + hexIdx] = 10 + hexIdx
        end
        local CHUNK_SIZE = 4096
        local YIELD_THRESHOLD = 262144
        local unpackFn = table.unpack or unpack
        local keyLen = #keyStr
        local keyBytes = { string.byte(keyStr, 1, keyLen) }
        local keySchedule = {}
        for idx = 0, keyLen - 1 do
            keySchedule[idx] = keyBytes[((idx + keyBytes[idx + 1]) % keyLen) + 1]
        end
        local bxor, charFn, byteFn, concatFn = bit32.bxor, string.char, string.byte, table.concat
        local cipherLen = #hexCipher
        local shouldYield = cipherLen > YIELD_THRESHOLD and task and task.wait
        local outChunks = {}
        local keyPos = 0
        local lastYield = os.clock()
        local inPos = 1
        while inPos <= cipherLen do
            local chunkEnd = inPos + CHUNK_SIZE - 1
            if chunkEnd > cipherLen then
                chunkEnd = cipherLen
            end
            local rawChunk = { byteFn(hexCipher, inPos, chunkEnd) }
            local decodedBytes = {}
            local decodedCount = 0
            for idx = 1, #rawChunk - 1, 2 do
                local hiNibble, loNibble = hexLookup[rawChunk[idx]], hexLookup[rawChunk[idx + 1]]
                if hiNibble and loNibble then
                    decodedCount = decodedCount + 1
                    decodedBytes[decodedCount] = bxor(hiNibble * 16 + loNibble, keySchedule[keyPos])
                    keyPos = keyPos + 1
                    if keyPos == keyLen then
                        keyPos = 0
                    end
                end
            end
            local charParts = {}
            for partStart = 1, decodedCount, 1024 do
                local partEnd = partStart + 1023
                if partEnd > decodedCount then
                    partEnd = decodedCount
                end
                charParts[#charParts + 1] = charFn(unpackFn(decodedBytes, partStart, partEnd))
            end
            outChunks[#outChunks + 1] = concatFn(charParts)
            inPos = chunkEnd + 1
            if shouldYield and os.clock() - lastYield > getYieldBudget() then
                task.wait()
                lastYield = os.clock()
            end
        end
        return concatFn(outChunks)
    end
    local verifiedRunnerKey = nil
    local function decryptPayloadWithToken(cipherHex, token)
        return hexXorDecrypt(cipherHex, token .. (verifiedRunnerKey or runnerKey))
    end

    -- [16] Device ID / HWID & Executor Fingerprinting

    local DEVICE_ID_FILE = "luaprotect_device.id"
    local function getOrCreateDeviceId()
        local deviceId
        pcall(function()
            if isfile and readfile and isfile(DEVICE_ID_FILE) then
                local savedId = tostring(readfile(DEVICE_ID_FILE)):gsub("%s", "")
                if savedId:match("^LP%-%x+$") and #savedId >= 35 then
                    deviceId = savedId
                end
            end
        end)
        if deviceId then
            return deviceId
        end
        pcall(function()
            if not writefile then
                return
            end
            local httpSvc = game:GetService("HttpService")
            local newId = "LP-" .. (httpSvc:GenerateGUID(false) .. httpSvc:GenerateGUID(false)):gsub("[^%x]", ""):lower()
            writefile(DEVICE_ID_FILE, newId)
            if isfile and readfile and isfile(DEVICE_ID_FILE) and tostring(readfile(DEVICE_ID_FILE)):gsub("%s", "") == newId then
                deviceId = newId
            end
        end)
        return deviceId
    end
    local hwid = "Fallback-HWID-" .. tostring(userId)
    pcall(function()
        if gethwid then
            hwid = gethwid()
        elseif syn and syn.gethwid then
            hwid = syn.gethwid()
        else
            hwid = getOrCreateDeviceId() or hwid
        end
    end)
    local executorName = "Unknown"
    pcall(function()
        local function lookupGlobal(globalName)
            if getgenv then
                local genvOk, genvVal = pcall(function() return getgenv()[globalName] end)
                if genvOk and genvVal ~= nil then
                    return genvVal
                end
            end
            if _G then
                local gOk, gVal = pcall(function() return _G[globalName] end)
                if gOk and gVal ~= nil then
                    return gVal
                end
            end
            if shared then
                local sOk, sVal = pcall(function() return shared[globalName] end)
                if sOk and sVal ~= nil then
                    return sVal
                end
            end
            local getterFn = ({
                identifyexecutor = function() return identifyexecutor end,
                getexecutorname = function() return getexecutorname end,
                getexecutor = function() return getexecutor end,
                getexecutorinfo = function() return getexecutorinfo end,
            })[globalName]
            if getterFn then
                local getOk, getVal = pcall(getterFn)
                if getOk and getVal ~= nil then
                    return getVal
                end
            end
            return nil
        end
        local identFn = lookupGlobal("identifyexecutor") or lookupGlobal("getexecutorname") or lookupGlobal("getexecutor") or (syn and syn.identifyexecutor) or (delta and delta.identifyexecutor) or (fluxus and fluxus.identifyexecutor)
        if type(identFn) == "function" then
            local idOk, execResult, execVersion = pcall(identFn)
            if idOk and execResult then
                if type(execResult) == "string" and execResult ~= "" then
                    local verSuffix = (type(execVersion) == "string" and execVersion ~= "") and (" " .. execVersion) or ""
                    executorName = execResult .. verSuffix
                elseif type(execResult) == "table" then
                    executorName = tostring(execResult.name or execResult.Name or execResult[1] or "Unknown")
                end
            end
        end
        if executorName == "Unknown" then
            local infoFn = lookupGlobal("getexecutorinfo")
            if type(infoFn) == "function" then
                local infoOk, infoResult = pcall(infoFn)
                if infoOk and infoResult then
                    if type(infoResult) == "table" then
                        executorName = tostring(infoResult.name or infoResult.Name or infoResult[1] or "Unknown")
                    elseif type(infoResult) == "string" and infoResult ~= "" then
                        executorName = infoResult
                    end
                end
            end
        end
        if executorName == "Unknown" then
            if lookupGlobal("POTASSIUM_LOADED") or lookupGlobal("potassium") then
                executorName = "Potassium"
            elseif lookupGlobal("SOLARA_LOADED") or lookupGlobal("solara") then
                executorName = "Solara"
            elseif lookupGlobal("WAVE_LOADED") or lookupGlobal("wave") then
                executorName = "Wave"
            elseif lookupGlobal("DELTA_LOADED") or lookupGlobal("delta") then
                executorName = "Delta"
            elseif lookupGlobal("CODEX_LOADED") or lookupGlobal("codex") then
                executorName = "Codex"
            elseif lookupGlobal("MACSPLOIT_LOADED") or lookupGlobal("macsploit") then
                executorName = "MacSploit"
            elseif lookupGlobal("VELOCITY_LOADED") or lookupGlobal("velocity") then
                executorName = "Velocity"
            elseif lookupGlobal("VOLT_LOADED") or lookupGlobal("volt") then
                executorName = "Volt"
            elseif lookupGlobal("XENO_LOADED") or lookupGlobal("xeno") then
                executorName = "Xeno"
            elseif lookupGlobal("SWIFT_LOADED") or lookupGlobal("swift") then
                executorName = "Swift"
            elseif lookupGlobal("KRNL_LOADED") or lookupGlobal("krnl") then
                executorName = "KRNL"
            elseif lookupGlobal("HYDROGEN_LOADED") or lookupGlobal("hydrogen") then
                executorName = "Hydrogen"
            elseif lookupGlobal("FLUXUS_LOADED") or lookupGlobal("fluxus") then
                executorName = "Fluxus"
            elseif lookupGlobal("ARCEUS_LOADED") or lookupGlobal("arceus") then
                executorName = "Arceus"
            elseif lookupGlobal("CELERY_LOADED") or lookupGlobal("celery") then
                executorName = "Celery"
            elseif lookupGlobal("APPLEWARE_LOADED") or lookupGlobal("appleware") then
                executorName = "Appleware"
            elseif lookupGlobal("CUBIX_LOADED") or lookupGlobal("cubix") then
                executorName = "Cubix"
            elseif lookupGlobal("NEZUR_LOADED") or lookupGlobal("nezur") then
                executorName = "Nezur"
            elseif lookupGlobal("REAL_LOADED") or lookupGlobal("real") then
                executorName = "Real"
            elseif lookupGlobal("MADIUM_LOADED") or lookupGlobal("madium") then
                executorName = "Madium"
            elseif lookupGlobal("COSMIC_LOADED") or lookupGlobal("cosmic") then
                executorName = "Cosmic"
            elseif syn then
                executorName = "Synapse"
            end
        end
    end)
    local isAllowedHookExecutor = false
    pcall(function()
        local execLower = string.lower(tostring(executorName or ""))
        isAllowedHookExecutor = execLower:find("xeno", 1, true) ~= nil or execLower:find("solara", 1, true) ~= nil or execLower:find("delta", 1, true) ~= nil or execLower:find("potassium", 1, true) ~= nil or execLower:find("arceus", 1, true) ~= nil or execLower:find("^real%f[%A]") ~= nil
    end)
    local isEnvTampered = false
    pcall(function()
        if type(math) ~= "table" or type(math.floor) ~= "function" then
            isEnvTampered = true
        end
        if type(string) ~= "table" or type(string.byte) ~= "function" or type(string.char) ~= "function" then
            isEnvTampered = true
        end
        if type(table) ~= "table" or type(table.concat) ~= "function" or type(table.insert) ~= "function" then
            isEnvTampered = true
        end
        if type(bit32) ~= "table" or type(bit32.bxor) ~= "function" then
            isEnvTampered = true
        end
    end)
    if isEnvTampered then
        runnerKey = string.reverse(tostring(runnerKey)) .. "_TAMPERED"
    end

    -- [17] Shared Cross-Execution Store & Direct Import Branch

    local storeSlot = (scriptId ~= "" and scriptId ~= "TrQhGLajbtsI1znY") and tostring(scriptId) or "default"
    local sharedStore = nil
    pcall(function()
        local envRoot = (getgenv and getgenv()) or shared or _G
        if envRoot then
            if type(envRoot._luaprotect_store) ~= "table" then
                envRoot._luaprotect_store = {
                    sockets = {},
                    sessions = {},
                    invocations = {},
                    executed = {},
                    keys = {},
                    rids = {},
                    run_ids = {},
                }
            end
            sharedStore = envRoot._luaprotect_store
            if type(sharedStore.closed) ~= "table" then
                sharedStore.closed = setmetatable({}, { __mode = "k" })
            end
            if getgenv then
                getgenv()._luaprotect_store = sharedStore
            end
            if shared then
                shared._luaprotect_store = sharedStore
            end
            if _G then
                _G._luaprotect_store = sharedStore
            end
        end
    end)
    if sharedStore then
        if sharedStore.fk_keys and sharedStore.fk_keys[storeSlot] then
            blockDecryptor.sk = sharedStore.fk_keys[storeSlot]
        end
    end
    markCheckpoint("store ready")
    local initGenv = getGenvSafe()
    local existingSocket = (sharedStore and sharedStore.sockets[storeSlot]) or (storeSlot == "default" and ((initGenv and initGenv.sentinel_ws) or (shared and shared.sentinel_ws) or (_G and _G.sentinel_ws)) or nil)
    local storedKey = (sharedStore and sharedStore.keys[storeSlot]) or (storeSlot == "default" and ((initGenv and initGenv._luaprotect_key) or (shared and shared._luaprotect_key) or (_G and _G._luaprotect_key)) or nil)
    local storedRunnerId = (sharedStore and sharedStore.rids[storeSlot]) or (storeSlot == "default" and ((initGenv and initGenv._luaprotect_rid) or (shared and shared._luaprotect_rid) or (_G and _G._luaprotect_rid)) or nil)
    local storedRunId = (sharedStore and sharedStore.run_ids[storeSlot]) or (storeSlot == "default" and ((initGenv and initGenv._luaprotect_run_id) or (shared and shared._luaprotect_run_id) or (_G and _G._luaprotect_run_id)) or nil)
    if isContinuousReconnect then
        if handoffRunnerId ~= "" then
            storedRunnerId = handoffRunnerId
        end
        if handoffKey ~= "" then
            storedKey = handoffKey
        end
        if handoffRunId ~= "" then
            storedRunId = handoffRunId
        end
    end
    local isNestedImport = ((runnerConfig.NESTED_IMPORT ~= nil and runnerConfig.NESTED_IMPORT ~= "") and runnerConfig.NESTED_IMPORT or "0") == "1"
    local registerInvocationLater = false
    local lastConnectAttemptAt = 0
    local currentInvocationId = table.concat({
        tostring(os.time()),
        tostring(math.floor(os.clock() * 1000000)),
        tostring(math.random(100000, 999999)),
        tostring({}),
    }, ":")
    local activeInvocationId = (getGenvSafe() and getGenvSafe().sentinel_invocation) or (shared and shared.sentinel_invocation) or (_G and _G.sentinel_invocation)
    if sharedStore and sharedStore.invocations[storeSlot] then
        activeInvocationId = sharedStore.invocations[storeSlot]
    elseif storeSlot ~= "default" then
        activeInvocationId = nil
    end
    if not isNestedImport and not isContinuousReconnect then
        if sharedStore then
            sharedStore.invocations[storeSlot] = currentInvocationId
        end
        if storeSlot == "default" then
            do
                local genvRef = getGenvSafe()
                if genvRef then
                    genvRef.sentinel_invocation = currentInvocationId
                end
            end
            if shared then
                shared.sentinel_invocation = currentInvocationId
            end
            if _G then
                _G.sentinel_invocation = currentInvocationId
            end
        end
        activeInvocationId = currentInvocationId
        if sharedStore then
            sharedStore.executed[storeSlot] = {}
        end
        if storeSlot == "default" then
            do
                local genvRef = getGenvSafe()
                if genvRef then
                    genvRef._luaprotect_executed = {}
                end
            end
            if shared then
                shared._luaprotect_executed = {}
            end
            if _G then
                _G._luaprotect_executed = {}
            end
        end
    end
    local directImportMode = false -- dead flag (when true, fetches /api/script-content/ directly)
    if isNestedImport and not directImportMode then
        registerInvocationLater = true
    end
    if directImportMode then
        local importSucceeded = false
        local requestFn = (syn and syn.request) or request or http_request or (http and http.request)
        local importRunnerId, importKey = nil, nil
        local lastApiError = nil
        local lastRequestId = nil
        do
            local keyUrl = hostUrl .. "/api/runner-key?scriptId=" .. scriptId
            local keyBody = nil
            local maxAttempts = 3
            for attempt = 1, maxAttempts do
                keyBody = nil
                lastApiError = nil
                local tryHttpGet = false
                if requestFn then
                    local reqOk, resp = pcall(requestFn, { Url = keyUrl, Method = "GET" })
                    if reqOk and resp then
                        lastApiError = tostring(resp.StatusCode or resp.status or "unknown")
                        lastRequestId = resp.Headers and (resp.Headers["X-LuaProtect-Request-Id"] or resp.Headers["x-luaprotect-request-id"])
                        local respCode = tonumber(resp.StatusCode or resp.status)
                        if respCode == 200 then
                            keyBody = resp.Body
                        elseif respCode == 429 then
                            local retrySec = 5
                            pcall(function()
                                local hdrs = resp.Headers or resp.headers or {}
                                local retryHdr = hdrs["Retry-After"] or hdrs["retry-after"]
                                if retryHdr then
                                    retrySec = tonumber(retryHdr) or 5
                                end
                            end)
                            cancellableWait(retrySec)
                        end
                    else
                        lastApiError = "request-error"
                        tryHttpGet = true
                    end
                else
                    tryHttpGet = true
                end
                if not keyBody and tryHttpGet and statusCode ~= 429 then -- Note: original loader references undefined global 'statusCode'
                    local getOk, getBody = pcall(function() return game:HttpGet(keyUrl) end)
                    if getOk then
                        keyBody = getBody
                    else
                        lastApiError = lastApiError or "httpget-error"
                    end
                end
                if keyBody then
                    break
                end
            end
            if keyBody then
                local decOk, keyJson = pcall(HttpService.JSONDecode, HttpService, keyBody)
                if decOk and keyJson and keyJson.runnerId and keyJson.key then
                    importRunnerId = tostring(keyJson.runnerId)
                    importKey = tostring(keyJson.key)
                end
            end
        end
        if importKey and importRunnerId then
            local contentUrl = hostUrl .. ("/api/script-content/") .. scriptId
            local timestampStr = tostring(os.time())
            pcall(function()
                local serverNow = workspace:GetServerTimeNow()
                if serverNow and serverNow > 0 then
                    timestampStr = tostring(math.floor(serverNow))
                end
            end)
            local nonceChars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
            local nonceParts = {}
            local rng = Random.new()
            for idx = 1, 16 do
                local charIdx = rng:NextInteger(1, #nonceChars)
                table.insert(nonceParts, nonceChars:sub(charIdx, charIdx))
            end
            nonceParts = table.concat(nonceParts)
            local sigInput = tostring(userId) .. "." .. tostring(hwid) .. "." .. timestampStr .. "." .. nonceParts .. ".0"
            local sigHex = crypto.hmac(importKey, sigInput)
            local scriptBody = nil
            local signedOk = false
            if requestFn then
                local reqOk, resp = pcall(requestFn, {
                    Url = contentUrl,
                    Method = "GET",
                    Headers = {
                        ["X-Signature"] = sigHex,
                        ["X-Timestamp"] = timestampStr,
                        ["X-Nonce"] = nonceParts,
                        ["X-User-Id"] = tostring(userId),
                        ["X-Hwid"] = tostring(hwid),
                        ["X-Runner-Id"] = importRunnerId,
                    },
                })
                if reqOk and resp and resp.StatusCode == 200 then
                    scriptBody = resp.Body
                    signedOk = true
                end
            end
            if not scriptBody and not signedOk then
                lastApiError = lastApiError or "signed-request-failed"
            end
            if scriptBody then
                local refused = false
                if not signedOk then
                    if scriptBody:sub(1, 1) == "{" then
                        pcall(function()
                            local errJson = HttpService:JSONDecode(scriptBody)
                            if errJson and (errJson.error or errJson.message) then
                                logErrorAndToast("Import error: " .. tostring(errJson.error or errJson.message))
                            end
                        end)
                        refused = true
                    elseif scriptBody:sub(1, 2) == "--" then
                        logErrorAndToast("Import refused: " .. scriptBody:sub(1, 120))
                        refused = true
                    end
                end
                if not refused then
                    scriptBody = scriptBody:gsub("\239\187\191", "")
                    scriptBody = scriptBody:gsub("\226\128[\139-\143]", "")
                    local loadedFn, loadErr = loadstring(scriptBody)
                    if loadedFn then
                        importSucceeded = true
                        local execOk, execErr = pcall(loadedFn)
                        if not execOk then
                            logErrorAndToast("Import execution error: " .. tostring(execErr))
                        end
                    else
                        logErrorAndToast("Import loadstring error: " .. tostring(loadErr))
                    end
                end
            else
                local detailSuffix = lastApiError and (" (API check " .. tostring(lastApiError) .. (lastRequestId and (", request " .. tostring(lastRequestId)) or "") .. ")") or ""
                showWarningOrErrorToast("Failed to import script " .. scriptId .. detailSuffix)
            end
        else
            showWarningOrErrorToast("Could not mint import key for " .. scriptId .. " - falling back to live delivery")
        end
        if importSucceeded then
            return
        end
        registerInvocationLater = true
    end
    if registerInvocationLater and not isContinuousReconnect then
        if sharedStore then
            sharedStore.invocations[storeSlot] = currentInvocationId
        end
        if storeSlot == "default" then
            do
                local genvRef = getGenvSafe()
                if genvRef then
                    genvRef.sentinel_invocation = currentInvocationId
                end
            end
            if shared then
                shared.sentinel_invocation = currentInvocationId
            end
            if _G then
                _G.sentinel_invocation = currentInvocationId
            end
        end
        activeInvocationId = currentInvocationId
    end

    -- [18] Runner Credentials & HMAC-Signed HTTP Requests

    local function ensureRunnerCredentials(forceRefresh)
        if not forceRefresh and runnerKey and runnerKey ~= "" and runnerKey ~= ("{{" .. "RUNNER_KEY}}") and runnerId and runnerId ~= "" and runnerId ~= ("{{" .. "RUNNER_ID}}") then
            if sharedStore then
                sharedStore.keys[storeSlot] = runnerKey
                sharedStore.rids[storeSlot] = runnerId
            end
            if storeSlot == "default" then
                do
                    local genvRef = getGenvSafe()
                    if genvRef then
                        genvRef._luaprotect_key = runnerKey
                        genvRef._luaprotect_rid = runnerId
                    end
                end
                if shared then
                    shared._luaprotect_key = runnerKey
                    shared._luaprotect_rid = runnerId
                end
                if _G then
                    _G._luaprotect_key = runnerKey
                    _G._luaprotect_rid = runnerId
                end
            end
            return true
        end
        if isContinuousReconnect and not forceRefresh then
            if not storedRunnerId or not storedRunId or not storedKey then
                logErrorAndToast("Cannot restore continuous session identity; please re-execute the script")
                return false
            end
            runnerId = tostring(storedRunnerId)
            runnerKey = tostring(storedKey)
            return true
        end
        local keyUrl = hostUrl .. ("/api/runner-key")
        if scriptId ~= "" and scriptId ~= "TrQhGLajbtsI1znY" then
            keyUrl = keyUrl .. "?scriptId=" .. scriptId
        end
        local respBody = nil
        local lastStatus = nil
        local maxAttempts = 3
        for attempt = 1, maxAttempts do
            respBody = nil
            lastStatus = nil
            local tryHttpGet = false
            local httpStatus = nil
            local requestFn = (syn and syn.request) or request or http_request or (http and http.request)
            if requestFn then
                local reqOk, resp = pcall(requestFn, {
                    Url = keyUrl,
                    url = keyUrl,
                    Method = "GET",
                    method = "GET",
                    Headers = {
                        ["User-Agent"] = ("Roblox/WinInet"),
                    },
                })
                if reqOk and type(resp) == "table" then
                    httpStatus = tonumber(resp.StatusCode or resp.status or resp.status_code)
                    lastStatus = tostring(httpStatus or "unknown")
                    if httpStatus == 200 then
                        respBody = resp.Body or resp.body
                    elseif httpStatus == 429 then
                        local retrySec = 5
                        pcall(function()
                            local hdrs = resp.Headers or resp.headers or {}
                            local retryHdr = hdrs["Retry-After"] or hdrs["retry-after"]
                            if retryHdr then
                                retrySec = tonumber(retryHdr) or 5
                            end
                        end)
                        cancellableWait(retrySec)
                    else
                        tryHttpGet = true
                    end
                else
                    lastStatus = "request-error"
                    tryHttpGet = true
                end
            else
                tryHttpGet = true
            end
            if not respBody and tryHttpGet and (not httpStatus or httpStatus ~= 429) then
                local getOk, getBody = pcall(function() return game:HttpGet(keyUrl) end)
                if getOk and getBody and getBody ~= "" then
                    respBody = getBody
                else
                    lastStatus = lastStatus or "httpget-error"
                end
            end
            if respBody then
                break
            end
            if attempt < maxAttempts then
                task.wait(attempt * 1.5)
            end
        end
        if respBody then
            local decOk, keyJson = pcall(HttpService.JSONDecode, HttpService, respBody)
            if decOk and keyJson and keyJson.runnerId and keyJson.key then
                runnerId = keyJson.runnerId
                runnerKey = keyJson.key
                if sharedStore then
                    sharedStore.keys[storeSlot] = keyJson.key
                    sharedStore.rids[storeSlot] = keyJson.runnerId
                end
                if storeSlot == "default" then
                    do
                        local genvRef = getGenvSafe()
                        if genvRef then
                            genvRef._luaprotect_key = keyJson.key
                            genvRef._luaprotect_rid = keyJson.runnerId
                        end
                    end
                    if shared then
                        shared._luaprotect_key = keyJson.key
                        shared._luaprotect_rid = keyJson.runnerId
                    end
                    if _G then
                        _G._luaprotect_key = keyJson.key
                        _G._luaprotect_rid = keyJson.runnerId
                    end
                end
                return true
            end
        end
        logErrorAndToast("Failed to fetch runner key (API check " .. tostring(lastStatus or "unknown") .. ")")
        return false
    end
    markCheckpoint("closing old socket")
    pcall(function()
        local oldSocket = (sharedStore and sharedStore.sockets[storeSlot])
        if not oldSocket and storeSlot == "default" then
            oldSocket = (getgenv and getgenv().sentinel_ws) or (shared and shared.sentinel_ws) or (_G and _G.sentinel_ws)
        end
        if sharedStore then
            sharedStore.sockets[storeSlot] = nil
        end
        if storeSlot == "default" then
            if getgenv and getgenv().sentinel_ws == oldSocket then
                getgenv().sentinel_ws = nil
            end
            if shared and shared.sentinel_ws == oldSocket then
                shared.sentinel_ws = nil
            end
            if _G and _G.sentinel_ws == oldSocket then
                _G.sentinel_ws = nil
            end
        end
    end)
    markCheckpoint("old socket closed")
    decryptMetrics.gc()
    if storeSlot == "default" then
        do
            local genvRef = getGenvSafe()
            if genvRef then
                genvRef.sentinel_reconnect = false
            end
        end
    end
    local function signedPostRequest(url, bodyObj, isReconnect)
        local bodyJson = jsonEncode(bodyObj)
        local timestampStr = tostring(os.time())
        pcall(function()
            local serverNow = workspace:GetServerTimeNow()
            if serverNow and serverNow > 0 then
                timestampStr = tostring(math.floor(serverNow))
            end
        end)
        local nonceChars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
        local nonceParts = {}
        local rng = Random.new()
        for idx = 1, 16 do
            local charIdx = rng:NextInteger(1, #nonceChars)
            table.insert(nonceParts, nonceChars:sub(charIdx, charIdx))
        end
        nonceParts = table.concat(nonceParts)
        local reconnectFlag = (function(flagVal) return flagVal and "1" or "0" end)(isReconnect)
        local sigInput = tostring(userId) .. "." .. tostring(hwid) .. "." .. timestampStr .. "." .. nonceParts .. "." .. reconnectFlag .. "." .. tostring(bodyObj.sessionId or "") .. "." .. tostring(bodyObj.runId or "")
        local signingKey = runnerKey
        local isAuthTokenReq = url:find("/api/auth/token", 1, true) ~= nil
        local sigHex = crypto.hmac(signingKey, sigInput)
        local headers = {
            ["Content-Type"] = "application/json",
            ["User-Agent"] = ("Roblox/WinInet"),
            ["X-Signature"] = sigHex,
            ["X-Timestamp"] = timestampStr,
            ["X-Nonce"] = nonceParts,
        }
        local requestFn = (syn and syn.request) or request or http_request or (http and http.request)
        if requestFn then
            local reqOk, resp = pcall(requestFn, { Url = url, Method = "POST", Headers = headers, Body = bodyJson })
            if reqOk and type(resp) == "table" then
                local statusCode = tonumber(resp.StatusCode or resp.status or resp.status_code) or (resp.Success == true and 200 or nil)
                resp = {
                    StatusCode = statusCode,
                    Body = resp.Body or resp.body or "",
                    Headers = resp.Headers or resp.headers,
                }
                if not statusCode then
                    return false, "NETWORK_ERROR response had no status code"
                end
                if statusCode <= 0 then
                    return false, "NETWORK_ERROR HTTP " .. tostring(statusCode) .. " (no response from the server)"
                end
                if resp.StatusCode == 200 then
                    if isAuthTokenReq then
                        verifiedRunnerKey = signingKey
                    end
                    return true, resp.Body
                elseif resp.StatusCode == 429 then
                    local retrySec = 5
                    pcall(function()
                        local hdrs = resp.Headers or resp.headers or {}
                        local retryHdr = hdrs["Retry-After"] or hdrs["retry-after"]
                        if retryHdr then
                            retrySec = tonumber(retryHdr) or 5
                        end
                    end)
                    return false, "RATE_LIMITED", retrySec
                elseif resp.StatusCode == 409 then
                    return false, "SUPERSEDED"
                elseif resp.StatusCode == 423 then
                    local retrySec = 5
                    local errCode = "WRONG_GAME"
                    local errMsg = "This script is locked to a different game."
                    pcall(function()
                        local hdrs = resp.Headers or resp.headers or {}
                        local retryHdr = hdrs["Retry-After"] or hdrs["retry-after"]
                        if retryHdr then
                            retrySec = tonumber(retryHdr) or 5
                        end
                        local errJson = HttpService:JSONDecode(resp.Body)
                        if errJson then
                            if errJson.error then
                                errCode = tostring(errJson.error)
                            end
                            if errJson.message then
                                errMsg = tostring(errJson.message)
                            end
                        end
                    end)
                    return false, errCode, retrySec, errMsg
                elseif resp.StatusCode == 403 then
                    return false, "BANNED:" .. tostring(resp.Body)
                elseif resp.StatusCode >= 500 or resp.StatusCode == 408 then
                    local retrySec = 5
                    pcall(function()
                        local hdrs = resp.Headers or resp.headers or {}
                        local retryHdr = hdrs["Retry-After"] or hdrs["retry-after"]
                        if retryHdr then
                            retrySec = tonumber(retryHdr) or 5
                        end
                    end)
                    local codeNum = tonumber(resp.StatusCode) or 0
                    local statusMsg
                    if codeNum == 502 or codeNum == 503 or codeNum == 504 then
                        statusMsg = "Server is restarting (HTTP " .. tostring(codeNum) .. ") - reconnecting"
                    elseif codeNum == 408 then
                        statusMsg = "Server timed out (HTTP 408) - reconnecting"
                    else
                        statusMsg = "Server error (HTTP " .. tostring(codeNum) .. ") - reconnecting"
                    end
                    return false, "SERVER_ERROR " .. statusMsg, retrySec
                else
                    return false, "HTTP " .. tostring(resp.StatusCode) .. ": " .. tostring(resp.Body)
                end
            end
            return false, "NETWORK_ERROR " .. tostring(resp)
        end
        local postOk, postRes = pcall(function()
            return HttpService:PostAsync(url, bodyJson, Enum.HttpContentType.ApplicationJson)
        end)
        if not postOk then
            local errStr = tostring(postRes)
            if errStr:find("SUPERSEDED", 1, true) or errStr:find("409", 1, true) then
                return false, "SUPERSEDED"
            end
            return false, "NETWORK_ERROR " .. errStr
        end
        if isAuthTokenReq then
            verifiedRunnerKey = signingKey
        end
        return postOk, postRes
    end

    -- [19] WebSocket Connection & HTTPS Long-Polling Fallback Transport

    local function connectWebSocket(wsEndpoint)
        local errors = {}
        local function tryWsConnect(providerName, connectFn)
            local connOk, wsConn = pcall(connectFn, wsEndpoint)
            if connOk and wsConn then
                if sharedStore then
                    local keepList = sharedStore.keep
                    if not keepList then
                        keepList = {}
                        sharedStore.keep = keepList
                    end
                    keepList[#keepList + 1] = wsConn
                end
                return wsConn
            end
            errors[#errors + 1] = providerName .. ": " .. (connOk and "returned nothing" or tostring(wsConn):gsub("%s+", " "):sub(1, 120))
        end
        local socket
        if WebSocket and WebSocket.connect then
            socket = tryWsConnect("WebSocket.connect", WebSocket.connect)
            if socket then
                return socket
            end
        end
        if WebSocket and WebSocket.new then
            socket = tryWsConnect("WebSocket.new", WebSocket.new)
            if socket then
                return socket
            end
        end
        if websocket and websocket.connect then
            socket = tryWsConnect("websocket.connect", websocket.connect)
            if socket then
                return socket
            end
        end
        if syn and syn.websocket and syn.websocket.connect then
            socket = tryWsConnect("syn.websocket", syn.websocket.connect)
            if socket then
                return socket
            end
        end
        return nil, (#errors > 0 and table.concat(errors, "; ") or "no WebSocket API")
    end
    local httpFallback = { failStreak = 0, skipDelay = false, untilAt = 0 }
    httpFallback.diagSent, httpFallback.diagSeen = 0, {}
    function httpFallback.diag(kind, msg, detail, phase)
        pcall(function()
            local requestFn = httpFallback.requestFn()
            if not requestFn or (httpFallback.diagSent >= 8 and kind ~= "gave_up") or httpFallback.diagSent >= 12 then
                return
            end
            local dedupeKey = tostring(kind) .. "|" .. tostring(msg)
            local nowSec = os.time()
            if httpFallback.diagSeen[dedupeKey] and nowSec - httpFallback.diagSeen[dedupeKey] < 30 then
                return
            end
            httpFallback.diagSeen[dedupeKey] = nowSec
            httpFallback.diagSent = httpFallback.diagSent + 1
            local eventObj = {
                kind = kind,
                message = tostring(msg or ""):sub(1, 400),
                detail = ((detail and tostring(detail) or "") .. (checkpoint > 0 and (" [checkpoint " .. checkpoint .. "]") or "")):sub(1, 1500),
                phase = phase,
                executor = tostring(executorName),
                scriptId = scriptId,
                userId = tostring(userId),
                version = nil and ("ctn " .. tostring(nil)) or "plain",
                placeId = tostring(game.PlaceId),
                transport = (httpFallback.active() and "https" or "ws"),
                wsHost = wsUrl:match("^wss?://([^/:]+)"),
                attempts = httpFallback.diagSent,
            }
            task.spawn(function()
                pcall(requestFn, {
                    Url = hostUrl .. "/api/runner-diag",
                    Method = "POST",
                    Headers = {
                        ["Content-Type"] = "application/json",
                    },
                    Body = jsonEncode({
                        events = { eventObj },
                    }),
                })
            end)
        end)
    end
    function httpFallback.requestFn()
        return (syn and syn.request) or request or http_request or (http and http.request)
    end
    function httpFallback.hasWsApi()
        return ((WebSocket and (WebSocket.connect or WebSocket.new)) or websocket or (syn and syn.websocket)) ~= nil
    end
    function httpFallback.active()
        local pollUntil = (sharedStore and sharedStore.pollUntil) or httpFallback.untilAt
        return os.time() < pollUntil
    end
    function httpFallback.noteWsFailure(reasonMsg, immediate)
        httpFallback.failStreak = httpFallback.failStreak + (immediate and 2 or 1)
        httpFallback.diag("ws_failed", reasonMsg or "WebSocket failed", "failure " .. httpFallback.failStreak, "connect")
        if httpFallback.failStreak < 2 or httpFallback.active() or not httpFallback.requestFn() then
            return false
        end
        httpFallback.failStreak = 0
        httpFallback.untilAt = os.time() + 1800
        if sharedStore then
            sharedStore.pollUntil = httpFallback.untilAt
        end
        httpFallback.skipDelay = true
        httpFallback.diag("fallback_on", "WebSocket blocked; switched to the HTTPS fallback", reasonMsg, "connect")
        return true
    end
    function httpFallback.call(action, payloadObj)
        local requestFn = httpFallback.requestFn()
        if not requestFn then
            return 0, ""
        end
        local reqOk, resp = pcall(requestFn, {
            Url = hostUrl .. "/api/lp/" .. action,
            Method = "POST",
            Headers = {
                ["Content-Type"] = "application/json",
                ["User-Agent"] = ("Roblox/WinInet"),
            },
            Body = jsonEncode(payloadObj),
        })
        if not reqOk or type(resp) ~= "table" then
            return 0, tostring(resp)
        end
        local statusCode = tonumber(resp.StatusCode or resp.status or resp.status_code) or (resp.Success == true and 200 or 0)
        return statusCode, resp.Body or resp.body or ""
    end
    function httpFallback.open(authToken)
        local openStatus, openBody = httpFallback.call("open", { token = authToken })
        if openStatus ~= 200 then
            return nil, (openStatus == 0 and ("no response (" .. tostring(openBody):sub(1, 100) .. ")") or ("HTTP " .. tostring(openStatus) .. " " .. tostring(openBody):gsub("%s+", " "):sub(1, 100)))
        end
        local decOk, openJson = pcall(HttpService.JSONDecode, HttpService, openBody)
        if not decOk or type(openJson) ~= "table" or type(openJson.sid) ~= "string" then
            return nil, "unexpected open response"
        end
        local sid = openJson.sid
        local pollSocket = {}
        local isClosed = false
        local listeners = {
            message = {},
            close = {},
            error = {},
        }
        local function makeSignal(handlerList)
            return {
                Connect = function(selfObj, handler)
                    handlerList[#handlerList + 1] = handler
                    return {
                        Disconnect = function()
                            for idx, item in ipairs(handlerList) do
                                if item == handler then
                                    table.remove(handlerList, idx)
                                    break
                                end
                            end
                        end,
                    }
                end,
            }
        end
        pollSocket.OnMessage, pollSocket.OnClose, pollSocket.OnError = makeSignal(listeners.message), makeSignal(listeners.close), makeSignal(listeners.error)
        local function emitClose(closeCode, closeReason)
            if isClosed then
                return
            end
            isClosed = true
            for idx, cb in ipairs({ table.unpack(listeners.close) }) do
                task.spawn(cb, closeCode, closeReason)
            end
        end
        local sendQueue, sendSeq, isFlushing = {}, 0, false
        local function flushSendQueue()
            if isFlushing or isClosed then
                return
            end
            isFlushing = true
            task.spawn(function()
                local failCount = 0
                while #sendQueue > 0 and not isClosed do
                    local batchCount, batchBytes = 0, 0
                    for idx = 1, math.min(#sendQueue, 32) do
                        if batchCount > 0 and batchBytes + #sendQueue[idx] > 180000 then
                            break
                        end
                        batchCount, batchBytes = batchCount + 1, batchBytes + #sendQueue[idx]
                    end
                    local framesBatch = {}
                    for idx = 1, batchCount do
                        framesBatch[idx] = sendQueue[idx]
                    end
                    local sendStatus = httpFallback.call("send", { sid = sid, seq = sendSeq, f = framesBatch })
                    if sendStatus == 200 then
                        failCount = 0
                        for idx = 1, batchCount do
                            table.remove(sendQueue, 1)
                        end
                        sendSeq = sendSeq + batchCount
                    elseif sendStatus == 404 or sendStatus == 409 then
                        break
                    elseif sendStatus == 400 or sendStatus == 413 then
                        for idx = 1, batchCount do
                            table.remove(sendQueue, 1)
                        end
                        sendSeq = sendSeq + batchCount
                    else
                        failCount = failCount + 1
                        if failCount > 5 then
                            emitClose(1006, "poll transport error (upload failed)")
                            break
                        end
                        task.wait(math.min(0.5 * 2 ^ failCount, 8))
                    end
                end
                isFlushing = false
            end)
        end
        function pollSocket:Send(frameData)
            if isClosed then
                error("socket closed")
            end
            sendQueue[#sendQueue + 1] = tostring(frameData)
            task.defer(flushSendQueue)
        end
        function pollSocket:Close()
            if isClosed then
                return
            end
            task.spawn(httpFallback.call, "close", { sid = sid })
            emitClose(1000, "")
        end
        task.spawn(function()
            local ackSeq, pollFailures = 0, 0
            while not isClosed do
                local pollStart = os.clock()
                local pollStatus, pollBody = httpFallback.call("poll", { sid = sid, ack = ackSeq })
                if isClosed then
                    break
                end
                if pollStatus == 200 then
                    local decOk, pollJson = pcall(HttpService.JSONDecode, HttpService, pollBody)
                    if decOk and type(pollJson) == "table" then
                        pollFailures = 0
                        local startSeq = tonumber(pollJson.s) or (ackSeq + 1)
                        local frames = type(pollJson.f) == "table" and pollJson.f or {}
                        for idx, frame in ipairs(frames) do
                            if startSeq + idx - 1 == ackSeq + 1 then
                                ackSeq = ackSeq + 1
                                for idx2, cb in ipairs({ table.unpack(listeners.message) }) do
                                    task.spawn(cb, frame)
                                end
                            end
                        end
                        if type(pollJson.c) == "table" then
                            emitClose(tonumber(pollJson.c[1]) or 1006, tostring(pollJson.c[2] or ""))
                            break
                        end
                        if #frames == 0 and os.clock() - pollStart < 1 then
                            task.wait(1)
                        end
                    else
                        pollFailures = pollFailures + 1
                        task.wait(1)
                    end
                elseif pollStatus == 404 then
                    emitClose(1006, "session expired")
                    break
                elseif pollStatus == 429 then
                    task.wait(2)
                else
                    pollFailures = pollFailures + 1
                    if pollFailures >= 6 then
                        emitClose(1006, "poll transport error (" .. tostring(pollStatus) .. ")")
                        break
                    end
                    task.wait(math.min(0.5 * 2 ^ pollFailures, 8))
                end
            end
        end)
        return pollSocket
    end

    -- [20] Session State, Script Key Discovery & Key Entry Modal

    local lastFailureReason = nil
    local BASE_MAX_RETRIES = 5
    local EXTENDED_MAX_RETRIES = 12
    local lastFailTransient = false
    local MIN_RETRY_DELAY = 2
    local MAX_RETRY_DELAY = 60
    local MIN_HEALTHY_UPTIME = 10
    local connectedAt = nil
    local wasHealthyConnection = false
    local MAX_CAPACITY_RETRIES = 6
    local CAPACITY_BASE_DELAY = 10
    local serverAtCapacity = false
    local sessionSuperseded = false
    local heartbeatThread = nil
    local function safeSocketSend(sock, data)
        if not sock then
            return false
        end
        local closedSet = sharedStore and sharedStore.closed
        if closedSet and closedSet[sock] then
            return false
        end
        if sock.Send then
            sock:Send(data)
        elseif sock.send then
            sock:send(data)
        end
        return true
    end
    local function safeSocketClose(sock)
        if not sock then
            return
        end
        local closedSet = sharedStore and sharedStore.closed
        if closedSet then
            if closedSet[sock] then
                return
            end
            closedSet[sock] = true
        end
        pcall(function()
            if sock.Close then
                sock:Close()
            elseif sock.close then
                sock:close()
            elseif sock.Disconnect then
                sock:Disconnect()
            elseif sock.disconnect then
                sock:disconnect()
            end
        end)
    end
    markCheckpoint("session starting")
    local prevSessionId = 0
    if sharedStore and type(sharedStore.sessions[storeSlot]) == "number" then
        prevSessionId = sharedStore.sessions[storeSlot]
    elseif storeSlot == "default" then
        local genvRef = getGenvSafe()
        if genvRef and type(genvRef.sentinel_session) == "number" then
            prevSessionId = math.max(prevSessionId, genvRef.sentinel_session)
        end
        if shared and type(shared.sentinel_session) == "number" then
            prevSessionId = math.max(prevSessionId, shared.sentinel_session)
        end
        if _G and type(_G.sentinel_session) == "number" then
            prevSessionId = math.max(prevSessionId, _G.sentinel_session)
        end
    end
    local sessionId = (isContinuousReconnect and tonumber(handoffSessionId)) or (isContinuousReconnect and prevSessionId) or (prevSessionId + 1)
    local runId = (isContinuousReconnect and storedRunId) or (tostring(os.time()) .. "-" .. tostring(math.random(100000, 999999)) .. "-" .. tostring(sessionId))
    if sharedStore then
        sharedStore.sessions[storeSlot] = sessionId
    end
    if storeSlot == "default" then
        do
            local genvRef = getGenvSafe()
            if genvRef then
                genvRef.sentinel_session = sessionId
            end
        end
        if shared then
            shared.sentinel_session = sessionId
        end
        if _G then
            _G.sentinel_session = sessionId
        end
    end
    local function isSessionActive()
        if sessionSuperseded then
            return false
        end
        if not isContinuousReconnect and activeInvocationId then
            if sharedStore and sharedStore.invocations[storeSlot] then
                if sharedStore.invocations[storeSlot] ~= activeInvocationId then
                    return false
                end
            elseif storeSlot == "default" then
                local genvRef = getGenvSafe()
                if genvRef and genvRef.sentinel_invocation and genvRef.sentinel_invocation ~= activeInvocationId then
                    return false
                end
                if shared and shared.sentinel_invocation and shared.sentinel_invocation ~= activeInvocationId then
                    return false
                end
                if _G and _G.sentinel_invocation and _G.sentinel_invocation ~= activeInvocationId then
                    return false
                end
            end
        end
        if sharedStore and type(sharedStore.sessions[storeSlot]) == "number" then
            if sharedStore.sessions[storeSlot] > sessionId then
                return false
            end
        elseif storeSlot == "default" then
            local genvRef = getGenvSafe()
            if genvRef and type(genvRef.sentinel_session) == "number" and genvRef.sentinel_session > sessionId then
                return false
            end
            if shared and type(shared.sentinel_session) == "number" and shared.sentinel_session > sessionId then
                return false
            end
            if _G and type(_G.sentinel_session) == "number" and _G.sentinel_session > sessionId then
                return false
            end
        end
        return true
    end
    cancellableWait = function(seconds)
        if seconds <= 0 then
            return
        end
        if seconds > 120 then
            seconds = 120
        end
        for secIdx = seconds - 1, 0, -1 do
            if not isSessionActive() then
                return
            end
            task.wait(1)
        end
    end
    if sharedStore and sharedStore.sockets[storeSlot] then
        sharedStore.sockets[storeSlot] = nil
    elseif storeSlot == "default" then
        local genvRef = getGenvSafe()
        if genvRef and genvRef.sentinel_ws then
            genvRef.sentinel_ws = nil
        end
        if shared and shared.sentinel_ws then
            shared.sentinel_ws = nil
        end
        if _G and _G.sentinel_ws then
            _G.sentinel_ws = nil
        end
    end
    local preScannedScriptKey = nil
    pcall(function()
        local function extractScriptKey(envTable)
            if type(envTable) ~= "table" then
                return nil
            end
            local rawKey = envTable.script_key or envTable.Script_Key or envTable.SCRIPT_KEY or envTable.key or envTable.Key
            if rawKey ~= nil and tostring(rawKey):match("%S") then
                return rawKey
            end
            return nil
        end
        if getgenv then
            preScannedScriptKey = extractScriptKey(getgenv())
        end
        if not preScannedScriptKey and _G then
            preScannedScriptKey = extractScriptKey(_G)
        end
        if not preScannedScriptKey and shared then
            preScannedScriptKey = extractScriptKey(shared)
        end
        if not preScannedScriptKey then
            for envLevel = 1, 12 do
                local fenvTable, fenvStatus = getfenvSafe(envLevel)
                if fenvStatus ~= "ok" then
                    break
                end
                preScannedScriptKey = extractScriptKey(fenvTable)
                if preScannedScriptKey then
                    break
                end
            end
        end
    end)
    local function getScriptKey()
        local foundKey = nil
        pcall(function()
            if getgenv and (getgenv().script_key or getgenv().key) then
                foundKey = getgenv().script_key or getgenv().key
            elseif _G and (_G.script_key or _G.key) then
                foundKey = _G.script_key or _G.key
            elseif shared and (shared.script_key or shared.key) then
                foundKey = shared.script_key or shared.key
            elseif getfenv then
                for envLevel = 1, 12 do
                    local fenvTable, fenvStatus = getfenvSafe(envLevel)
                    if fenvStatus ~= "ok" then
                        break
                    end
                    if fenvTable and (fenvTable.script_key or fenvTable.key) then
                        foundKey = fenvTable.script_key or fenvTable.key
                    end
                    if foundKey then
                        break
                    end
                end
            end
        end)
        if foundKey == nil then
            foundKey = preScannedScriptKey
        end
        return foundKey and tostring(foundKey):gsub("^%s*(.-)%s*$", "%1") or ""
    end
    checkpoint = 0
    if not ensureRunnerCredentials() then
        return
    end
    if not isContinuousReconnect then
        runId = tostring(runnerId) .. ":" .. runId
    end
    if sharedStore then
        sharedStore.run_ids[storeSlot] = runId
    end
    if storeSlot == "default" then
        do
            local genvRef = getGenvSafe()
            if genvRef then
                genvRef._luaprotect_run_id = runId
            end
        end
        if shared then
            shared._luaprotect_run_id = runId
        end
        if _G then
            _G._luaprotect_run_id = runId
        end
    end
    local connectionState = { pre = nil, rxAt = nil }
    connectionState.body = function(keyCodeArg, reconnectArg)
        return {
            userId = userId,
            username = playerName,
            placeId = placeId,
            jobId = jobId,
            gameId = gameId,
            hwid = hwid,
            scriptId = scriptId,
            scriptName = scriptName,
            executor = executorName,
            keyCode = keyCodeArg,
            runnerId = runnerId,
            isReconnect = reconnectArg or false,
            sessionId = sessionId,
            runId = runId,
            caps = { chunks = true, fk = true, sec2 = true, sec3 = true },
        }
    end
    if not isContinuousReconnect and isSessionActive() then
        local preAuth = { done = false }
        connectionState.pre = preAuth
        task.spawn(function()
            local authStart = os.clock()
            local authPack = table.pack(pcall(signedPostRequest, hostUrl .. "/api/auth/token", connectionState.body(getScriptKey(), false), false))
            if authPack[1] then
                preAuth.r = { authPack[2], authPack[3], authPack[4], authPack[5] }
            else
                preAuth.r = { false, "NETWORK_ERROR " .. tostring(authPack[2]) }
            end
            preAuth.ms = (os.clock() - authStart) * 1000
            preAuth.done = true
            markCheckpoint("auth reply")
            if preAuth.waiter then
                task.spawn(preAuth.waiter)
            end
        end)
    end
    local keyPromptClosed = false
    local showKeyPromptUI = function(onKeySubmitted, overrideKeyFlowUrl)
        local guiParent = getGuiParent()
        if not guiParent then
            return
        end
        destroyExistingGui("LuaProtectKeyUI")
        local keyGui = Instance.new("ScreenGui")
        keyGui.Name = "LuaProtectKeyUI"
        keyGui.ResetOnSpawn = false
        keyGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        applySafeInsets(keyGui)
        keyGui.DisplayOrder = 35
        pcall(function()
            if syn and syn.protect_gui then
                syn.protect_gui(keyGui)
            elseif protect_gui then
                protect_gui(keyGui)
            end
        end)
        local parentOk = pcall(function()
            keyGui.Parent = guiParent
        end)
        if not parentOk or not keyGui.Parent then
            pcall(function()
                keyGui.Parent = (localPlayer and (localPlayer:FindFirstChild("PlayerGui") or localPlayer:WaitForChild("PlayerGui", 5))) or CoreGui
            end)
        end
        local backdrop = Instance.new("TextButton")
        backdrop.Name = "Backdrop"
        backdrop.Size = UDim2.new(1, 0, 1, 0)
        backdrop.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
        backdrop.BackgroundTransparency = 1
        backdrop.BorderSizePixel = 0
        backdrop.Text = ""
        backdrop.AutoButtonColor = false
        backdrop.Parent = keyGui
        local card = Instance.new("Frame")
        card.Name = "KeyCard"
        card.AnchorPoint = Vector2.new(0.5, 0.5)
        card.Position = UDim2.new(0.5, 0, 0.5, 16)
        card.Size = UDim2.new(1, -24, 0, 0)
        card.AutomaticSize = Enum.AutomaticSize.Y
        card.BackgroundColor3 = themeBg
        card.BackgroundTransparency = 1
        card.BorderSizePixel = 0
        card.Parent = keyGui
        Instance.new("UICorner", card).CornerRadius = UDim.new(0, 3)
        local sizeConstraint = Instance.new("UISizeConstraint")
        sizeConstraint.MaxSize = Vector2.new(440, 600)
        sizeConstraint.Parent = card
        local cardStroke = Instance.new("UIStroke")
        cardStroke.Color = Color3.fromRGB(45, 45, 45)
        cardStroke.Transparency = 1
        cardStroke.Parent = card
        local cardPadding = Instance.new("UIPadding")
        cardPadding.PaddingTop, cardPadding.PaddingBottom = UDim.new(0, 22), UDim.new(0, 22)
        cardPadding.PaddingLeft, cardPadding.PaddingRight = UDim.new(0, 22), UDim.new(0, 22)
        cardPadding.Parent = card
        local cardLayout = Instance.new("UIListLayout")
        cardLayout.FillDirection = Enum.FillDirection.Vertical
        cardLayout.SortOrder = Enum.SortOrder.LayoutOrder
        cardLayout.Padding = UDim.new(0, 14)
        cardLayout.Parent = card
        local headerFrame = Instance.new("Frame")
        headerFrame.Size = UDim2.new(1, 0, 0, 36)
        headerFrame.BackgroundTransparency = 1
        headerFrame.LayoutOrder = 1
        headerFrame.Parent = card
        local iconBox = Instance.new("Frame")
        iconBox.Size = UDim2.new(0, 36, 0, 36)
        iconBox.BackgroundColor3 = themeAccent or Color3.fromRGB(168, 85, 247)
        iconBox.BackgroundTransparency = 0.86
        iconBox.BorderSizePixel = 0
        iconBox.Parent = headerFrame
        Instance.new("UICorner", iconBox).CornerRadius = UDim.new(0, 3)
        local iconImg = Instance.new("ImageLabel")
        iconImg.Size = UDim2.new(0, 22, 0, 22)
        iconImg.AnchorPoint = Vector2.new(0.5, 0.5)
        iconImg.Position = UDim2.new(0.5, 0, 0.5, 0)
        iconImg.BackgroundTransparency = 1
        iconImg.Image = "rbxassetid://10709752996"
        iconImg.ImageColor3 = themeAccent or Color3.fromRGB(168, 85, 247)
        iconImg.Parent = iconBox
        local titleLabel = Instance.new("TextLabel")
        titleLabel.Position = UDim2.new(0, 48, 0, 0)
        titleLabel.Size = UDim2.new(1, -84, 1, 0)
        titleLabel.BackgroundTransparency = 1
        titleLabel.Font = headerFont
        titleLabel.TextSize = 20
        titleLabel.TextColor3 = themeText
        titleLabel.TextXAlignment = Enum.TextXAlignment.Left
        titleLabel.Text = (scriptName ~= "" and scriptName) or "Authentication Required"
        titleLabel.Parent = headerFrame
        local closeBtn = Instance.new("TextButton")
        closeBtn.AnchorPoint = Vector2.new(1, 0.5)
        closeBtn.Position = UDim2.new(1, 0, 0.5, 0)
        closeBtn.Size = UDim2.new(0, 36, 0, 36)
        closeBtn.BackgroundTransparency = 1
        closeBtn.Font = headerFont
        closeBtn.TextSize = 16
        closeBtn.TextColor3 = themeMuted
        closeBtn.Text = "\21"
        closeBtn.Parent = headerFrame
        renderCloseCross(closeBtn)
        if discordInviteUrl ~= "" then
            titleLabel.Size = UDim2.new(1, -118, 1, 0)
            local discordColor = Color3.fromRGB(88, 101, 242)
            local discordBtn = Instance.new("TextButton")
            discordBtn.Name = "DiscordBtn"
            discordBtn.AnchorPoint = Vector2.new(1, 0.5)
            discordBtn.Position = UDim2.new(1, -46, 0.5, 0)
            discordBtn.Size = UDim2.new(0, 34, 0, 34)
            discordBtn.BackgroundColor3 = discordColor
            discordBtn.BorderSizePixel = 0
            discordBtn.AutoButtonColor = true
            discordBtn.Text = ""
            discordBtn.Parent = headerFrame
            Instance.new("UICorner", discordBtn).CornerRadius = UDim.new(0, 6)
            local discordIconUrl = nil
            if type(discordIconUrl) == "string" and discordIconUrl ~= "" then
                local discordImg = Instance.new("ImageLabel")
                discordImg.AnchorPoint = Vector2.new(0.5, 0.5)
                discordImg.Position = UDim2.new(0.5, 0, 0.5, 0)
                discordImg.Size = UDim2.new(0, 18, 0, 18)
                discordImg.BackgroundTransparency = 1
                discordImg.Image = discordIconUrl
                discordImg.ScaleType = Enum.ScaleType.Fit
                discordImg.Parent = discordBtn
            else
                local function addLogoPart(partSize, partPos, partRot, partCorner, partColor)
                    local partFrame = Instance.new("Frame")
                    partFrame.AnchorPoint = Vector2.new(0.5, 0.5)
                    partFrame.Size = partSize
                    partFrame.Position = partPos
                    partFrame.Rotation = partRot or 0
                    partFrame.BackgroundColor3 = partColor or Color3.fromRGB(255, 255, 255)
                    partFrame.BorderSizePixel = 0
                    partFrame.Active = false
                    partFrame.Parent = discordBtn
                    Instance.new("UICorner", partFrame).CornerRadius = partCorner
                    return partFrame
                end
                local whiteColor = Color3.fromRGB(255, 255, 255)
                addLogoPart(UDim2.new(0, 5, 0, 5), UDim2.new(0.5, -7, 0.5, -6), 45, UDim.new(0, 1), whiteColor)
                addLogoPart(UDim2.new(0, 5, 0, 5), UDim2.new(0.5, 7, 0.5, -6), 45, UDim.new(0, 1), whiteColor)
                addLogoPart(UDim2.new(0, 18, 0, 13), UDim2.new(0.5, 0, 0.5, 1), 0, UDim.new(0, 6), whiteColor)
                addLogoPart(UDim2.new(0, 3, 0, 5), UDim2.new(0.5, -3.5, 0.5, 1), 0, UDim.new(1, 0), discordColor)
                addLogoPart(UDim2.new(0, 3, 0, 5), UDim2.new(0.5, 3.5, 0.5, 1), 0, UDim.new(1, 0), discordColor)
            end
            discordBtn.MouseButton1Click:Connect(function()
                local copied = false
                pcall(function()
                    local clipboardFn = setclipboard or toclipboard or (syn and syn.write_clipboard)
                    if clipboardFn then
                        clipboardFn(discordInviteUrl)
                        copied = true
                    end
                end)
                pcall(function()
                    local openUrlFn = openurl or (syn and syn.open_url)
                    if openUrlFn then
                        openUrlFn(discordInviteUrl)
                    end
                end)
                if copied then
                    discordBtn.BackgroundColor3 = Color3.fromRGB(59, 165, 93)
                end
                task.delay(1.5, function()
                    if discordBtn.Parent then
                        discordBtn.BackgroundColor3 = discordColor
                    end
                end)
            end)
        end
        local promptLabel = Instance.new("TextLabel")
        promptLabel.Size = UDim2.new(1, 0, 0, 0)
        promptLabel.AutomaticSize = Enum.AutomaticSize.Y
        promptLabel.BackgroundTransparency = 1
        promptLabel.Font = bodyFont
        promptLabel.TextSize = 15
        promptLabel.TextColor3 = themeMuted
        promptLabel.TextWrapped = true
        promptLabel.TextXAlignment = Enum.TextXAlignment.Left
        promptLabel.Text = "Please enter your access key to continue."
        promptLabel.LayoutOrder = 2
        promptLabel.Parent = card
        local inputRow = Instance.new("Frame")
        inputRow.Size = UDim2.new(1, 0, 0, 52)
        inputRow.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        inputRow.BackgroundTransparency = 0.96
        inputRow.BorderSizePixel = 0
        inputRow.LayoutOrder = 3
        inputRow.Parent = card
        Instance.new("UICorner", inputRow).CornerRadius = UDim.new(0, 3)
        local keyInput = Instance.new("TextBox")
        keyInput.Position = UDim2.new(0, 16, 0, 0)
        keyInput.Size = UDim2.new(1, -114, 1, 0)
        keyInput.BackgroundTransparency = 1
        keyInput.Font = bodyFont
        keyInput.TextSize = 15
        keyInput.TextColor3 = themeText
        keyInput.TextXAlignment = Enum.TextXAlignment.Left
        keyInput.PlaceholderText = "Paste your key here..."
        keyInput.PlaceholderColor3 = themeMuted
        keyInput.Text = ""
        keyInput.ClearTextOnFocus = false
        keyInput.Parent = inputRow
        local submitBtn = Instance.new("TextButton")
        submitBtn.AnchorPoint = Vector2.new(1, 0.5)
        submitBtn.Position = UDim2.new(1, -8, 0.5, 0)
        submitBtn.Size = UDim2.new(0, 96, 0, 44)
        submitBtn.BackgroundColor3 = themeAccent or Color3.fromRGB(168, 85, 247)
        submitBtn.AutoButtonColor = true
        submitBtn.Font = headerFont
        submitBtn.TextSize = 15
        submitBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        submitBtn.Text = "Continue"
        submitBtn.Parent = inputRow
        Instance.new("UICorner", submitBtn).CornerRadius = UDim.new(0, 3)
        local activeFlowUrl = (overrideKeyFlowUrl ~= nil and overrideKeyFlowUrl ~= "") and overrideKeyFlowUrl or keyFlowUrl
        activeFlowUrl = (activeFlowUrl and activeFlowUrl ~= "") and tostring(activeFlowUrl):gsub("^%s*(.-)%s*$", "%1") or ""
        local statusLabel = Instance.new("TextLabel")
        statusLabel.Size = UDim2.new(1, 0, 0, 18)
        statusLabel.BackgroundTransparency = 1
        statusLabel.Font = bodyFont
        statusLabel.TextSize = 13
        statusLabel.TextColor3 = themeMuted
        statusLabel.TextXAlignment = Enum.TextXAlignment.Left
        statusLabel.Text = ""
        statusLabel.LayoutOrder = (activeFlowUrl ~= "") and 5 or 4
        statusLabel.Parent = card
        local getKeyBtn = nil
        if activeFlowUrl ~= "" then
            getKeyBtn = Instance.new("TextButton")
            getKeyBtn.Name = "GetKeyBtn"
            getKeyBtn.Size = UDim2.new(1, 0, 0, 44)
            getKeyBtn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            getKeyBtn.BackgroundTransparency = 0.94
            getKeyBtn.BorderSizePixel = 0
            getKeyBtn.AutoButtonColor = true
            getKeyBtn.Font = headerFont
            getKeyBtn.TextSize = 14
            getKeyBtn.TextColor3 = themeText
            getKeyBtn.Text = "Get Key"
            getKeyBtn.LayoutOrder = 4
            getKeyBtn.Parent = card
            Instance.new("UICorner", getKeyBtn).CornerRadius = UDim.new(0, 3)
            local getKeyStroke = Instance.new("UIStroke")
            getKeyStroke.Color = Color3.fromRGB(55, 55, 55)
            getKeyStroke.Transparency = 0.5
            getKeyStroke.Parent = getKeyBtn
            getKeyBtn.MouseButton1Click:Connect(function()
                local copied = false
                pcall(function()
                    local clipboardFn = setclipboard or toclipboard or (syn and syn.write_clipboard)
                    if clipboardFn then
                        clipboardFn(activeFlowUrl)
                        copied = true
                    end
                end)
                pcall(function()
                    local openUrlFn = openurl or (syn and syn.open_url)
                    if openUrlFn then
                        openUrlFn(activeFlowUrl)
                    end
                end)
                if copied then
                    getKeyBtn.Text = "Link Copied to Clipboard!"
                    statusLabel.Text = "Key link copied to clipboard. Complete checkpoints in your browser."
                else
                    getKeyBtn.Text = "Open in Browser"
                    statusLabel.Text = "Complete checkpoints: " .. activeFlowUrl
                end
                task.delay(2.5, function()
                    if getKeyBtn.Parent then
                        getKeyBtn.Text = "Get Key"
                    end
                    if statusLabel.Parent and (statusLabel.Text == "Key link copied to clipboard. Complete checkpoints in your browser." or statusLabel.Text:find("Complete checkpoints:", 1, true)) then
                        statusLabel.Text = ""
                    end
                end)
            end)
        end
        local isClosing = false
        local function closeKeyUI()
            if isClosing then
                return
            end
            isClosing = true
            keyPromptClosed = true
            pcall(function()
                if keyInput then
                    keyInput:ReleaseFocus()
                end
            end)
            task.spawn(function()
                pcall(function()
                    local closeTween = TweenInfo.new(0.25, Enum.EasingStyle.Quart, Enum.EasingDirection.In)
                    TweenService:Create(card, closeTween, { BackgroundTransparency = 1, Position = UDim2.new(0.5, 0, 0.5, 16) }):Play()
                    TweenService:Create(backdrop, closeTween, { BackgroundTransparency = 1 }):Play()
                    TweenService:Create(cardStroke, closeTween, { Transparency = 1 }):Play()
                    for idx, desc in ipairs(card:GetDescendants()) do
                        if desc:IsA("TextLabel") or desc:IsA("TextButton") or desc:IsA("TextBox") then
                            TweenService:Create(desc, closeTween, { TextTransparency = 1 }):Play()
                            if desc.BackgroundTransparency < 1 then
                                TweenService:Create(desc, closeTween, { BackgroundTransparency = 1 }):Play()
                            end
                        elseif desc:IsA("ImageLabel") or desc:IsA("ImageButton") then
                            TweenService:Create(desc, closeTween, { ImageTransparency = 1 }):Play()
                            if desc.BackgroundTransparency < 1 then
                                TweenService:Create(desc, closeTween, { BackgroundTransparency = 1 }):Play()
                            end
                        elseif desc:IsA("UIStroke") then
                            TweenService:Create(desc, closeTween, { Transparency = 1 }):Play()
                        elseif desc:IsA("Frame") then
                            TweenService:Create(desc, closeTween, { BackgroundTransparency = 1 }):Play()
                        end
                    end
                end)
                task.wait(0.3)
                pcall(function()
                    if keyGui then
                        keyGui:Destroy()
                    end
                end)
            end)
            task.delay(1, function()
                pcall(function()
                    if keyGui and keyGui.Parent then
                        keyGui:Destroy()
                    end
                end)
            end)
        end
        closeBtn.MouseButton1Click:Connect(function()
            onKeySubmitted("")
            closeKeyUI()
        end)
        backdrop.MouseButton1Click:Connect(function()
            closeKeyUI()
        end)
        attachMobileKeyboardLift(card, keyInput, UDim2.new(0.5, 0, 0.5, 0))
        local function handleSubmit()
            local enteredKey = keyInput.Text:gsub("^%s*(.-)%s*$", "%1")
            if enteredKey ~= "" then
                submitBtn.Text = "..."
                statusLabel.Text = "Checking key..."
                onKeySubmitted(enteredKey)
                closeKeyUI()
            end
        end
        submitBtn.MouseButton1Click:Connect(handleSubmit)
        keyInput.FocusLost:Connect(function(enterPressed)
            if enterPressed then
                handleSubmit()
            end
        end)
        local openTween = TweenInfo.new(0.25, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
        TweenService:Create(card, openTween, { BackgroundTransparency = 0.03, Position = UDim2.new(0.5, 0, 0.5, 0) }):Play()
        TweenService:Create(backdrop, openTween, { BackgroundTransparency = 0.45 }):Play()
        TweenService:Create(cardStroke, openTween, { Transparency = 0 }):Play()
    end
    markCheckpoint("loader ready")

    -- [21] Main Connection, Sec2 Transport, Frame Dispatch & Execution

    local runnerKeyRefreshCount = 0
    local function connectAndRun(isReconnect)
        if not isSessionActive() then
            return nil, true, "SUPERSEDED"
        end
        checkpoint = 0
        local currentKey = getScriptKey()
        markCheckpoint("connecting")
        local authOk, authResp, retryAfterSec, serverMsg
        local preReq = connectionState.pre
        connectionState.pre = nil
        if preReq then
            if not preReq.done then
                preReq.waiter = coroutine.running()
                coroutine.yield()
            end
            authOk, authResp, retryAfterSec, serverMsg = preReq.r[1], preReq.r[2], preReq.r[3], preReq.r[4]
            sessionDiag.netMs = sessionDiag.netMs + preReq.ms
        else
            local reqStart = os.clock()
            authOk, authResp, retryAfterSec, serverMsg = signedPostRequest(hostUrl .. "/api/auth/token", connectionState.body(currentKey, isReconnect), isReconnect)
            sessionDiag.netMs = sessionDiag.netMs + (os.clock() - reqStart) * 1000
        end
        sessionDiag.tries = sessionDiag.tries + 1
        if authOk then
            sessionDiag.rlStreak = 0
        end
        if not authOk then
            if authResp == "RATE_LIMITED" then
                sessionDiag.rlStreak = (sessionDiag.rlStreak or 0) + 1
                local waitSec = math.floor((retryAfterSec or 15) + math.random() * 3 + math.min((sessionDiag.rlStreak - 1) * 2, 20) + 0.5)
                lastFailureReason = "rate limited by the server (HTTP 429)"
                sessionDiag.lastFailWs = false
                sessionDiag.note("auth: rate limited, waiting " .. waitSec .. "s")
                cancellableWait(waitSec)
                return nil, false, "SHED"
            elseif authResp == "WRONG_GAME" or authResp == "GAME_RESTRICTED" then
                logErrorAndToast(serverMsg or "Wrong game - this script is locked to a different game", true)
                return nil, true, nil
            elseif authResp == "EXECUTOR_RESTRICTED" then
                logErrorAndToast(serverMsg or "Your executor is not approved for this script. Your account is NOT suspended - the script owner only allows specific executors.", true)
                return nil, true, nil
            elseif authResp and authResp:find("SUPERSEDED", 1, true) then
                sessionSuperseded = true
                return nil, true, "SUPERSEDED"
            elseif authResp and (authResp:find("KEY_REQUIRED") or authResp:find("Key Required")) then
                local existingKey = getScriptKey()
                local serverKeyFlowUrl = nil
                pcall(function()
                    local errJson = HttpService:JSONDecode((tostring(authResp):gsub("^BANNED:", "")))
                    if errJson and errJson.keyFlowUrl then
                        serverKeyFlowUrl = errJson.keyFlowUrl
                    end
                end)
                local hasKeyFlow = (serverKeyFlowUrl ~= nil and serverKeyFlowUrl ~= "") or (keyFlowUrl ~= "" and keyFlowUrl ~= "")
                if existingKey == "" and (showKeyPrompt or hasKeyFlow) then
                    local enteredKey
                    local promptDone = false
                    showKeyPromptUI(function(submittedKey)
                        enteredKey = submittedKey
                        promptDone = true
                    end, serverKeyFlowUrl)
                    local promptStart = os.clock()
                    local promptDeadline = os.clock() + 900
                    sessionDiag.keyPromptOpen = true
                    while not promptDone and isSessionActive() and os.clock() < promptDeadline do
                        task.wait(0.1)
                    end
                    sessionDiag.keyPromptOpen = false
                    sessionDiag.keyMs = sessionDiag.keyMs + (os.clock() - promptStart) * 1000
                    if enteredKey and enteredKey ~= "" then
                        do
                            local genvRef = getGenvSafe()
                            if genvRef then
                                genvRef.script_key = enteredKey
                            end
                        end
                        if _G then
                            _G.script_key = enteredKey
                        end
                        local retryOk, retryDone, retryKind = connectAndRun(isReconnect)
                        if not retryOk then
                            local genvRef = getGenvSafe()
                            if genvRef and genvRef.script_key == enteredKey then
                                genvRef.script_key = nil
                            end
                            if _G and _G.script_key == enteredKey then
                                _G.script_key = nil
                            end
                        end
                        return retryOk, retryDone, retryKind
                    end
                end
                local errText
                if existingKey == "" then
                    errText = "No key set. Use: script_key = \"YOUR_KEY\" then re-execute."
                else
                    local serverReason = ""
                    pcall(function()
                        local errJson = HttpService:JSONDecode((tostring(authResp):gsub("^BANNED:", "")))
                        if errJson and (errJson.message or errJson.error) then
                            serverReason = errJson.message or errJson.error
                        end
                    end)
                    errText = "Invalid key: \"" .. existingKey .. "\". " .. (serverReason ~= "" and serverReason or "Key not recognised.")
                end
                sessionSuperseded = true
                logErrorAndToast(errText, true)
                return nil, true, nil
            elseif authResp and type(authResp) == "string" and authResp:sub(1, 7) == "BANNED:" then
                local banText = "You are banned."
                pcall(function()
                    local banJsonStr = authResp:sub(8)
                    local banJson = HttpService:JSONDecode(banJsonStr)
                    if banJson then
                        banText = tostring(banJson.message or banJson.reason or banJson.error or "You are banned.")
                    end
                end)
                logErrorAndToast(banText, true)
                return nil, true, banText
            elseif authResp:find("SERVER_ERROR", 1, true) then
                local serverErrMsg = authResp:gsub("^SERVER_ERROR ", "")
                lastFailureReason = serverErrMsg
                sessionDiag.lastFailWs = false
                sessionDiag.note("auth: " .. serverErrMsg)
                sessionDiag.srvErrStreak = (sessionDiag.srvErrStreak or 0) + 1
                rotateAllHosts()
                if sessionDiag.srvErrStreak >= 3 or not serverErrMsg:find("restarting", 1, true) then
                    httpFallback.diag("network", serverErrMsg, "attempt " .. sessionDiag.srvErrStreak, "auth")
                end
                return nil, false, "TRANSIENT"
            elseif authResp:find("NETWORK_ERROR", 1, true) then
                local netErrMsg = authResp:gsub("^NETWORK_ERROR ", "")
                lastFailureReason = "network error (" .. netErrMsg .. ")"
                sessionDiag.lastFailWs = false
                sessionDiag.note("auth: network error " .. netErrMsg)
                httpFallback.diag("network", netErrMsg, nil, "auth")
                rotateAllHosts()
                return nil, false, "TRANSIENT"
            elseif authResp:find("Runner session expired", 1, true) and runnerKeyRefreshCount < 3 then
                runnerKeyRefreshCount = runnerKeyRefreshCount + 1
                if runnerKeyRefreshCount > 1 then
                    task.wait(runnerKeyRefreshCount)
                end
                if not ensureRunnerCredentials(true) then
                    return nil, true
                end
                return connectAndRun(isReconnect)
            else
                logErrorAndToast("Auth failed: " .. tostring(authResp):gsub("%s+", " "):sub(1, 140))
                return nil, true
            end
        end
        local jsonOk, authData = pcall(HttpService.JSONDecode, HttpService, authResp)
        if not jsonOk or not authData or not authData.token then
            logErrorAndToast("Bad auth response: " .. tostring(authResp):gsub("%s+", " "):sub(1, 140))
            lastFailureReason = "unexpected response from the server"
            sessionDiag.lastFailWs = false
            sessionDiag.note("auth: unexpected response " .. tostring(authResp):gsub("%s+", " "):sub(1, 80))
            return nil, false, "TRANSIENT"
        end
        runnerKeyRefreshCount = 0
        sessionDiag.srvErrStreak = 0
        if type(authData.fk) == "string" and authData.fk ~= "" then
            blockDecryptor.sk = authData.fk
            if sharedStore then
                sharedStore.fk_keys = sharedStore.fk_keys or {}
                sharedStore.fk_keys[storeSlot] = blockDecryptor.sk
            end
        end
        lastConnectAttemptAt = os.clock()
        do
            local genvRef = getGenvSafe()
            if genvRef then
                genvRef._luaprotect_last_connect_attempt = lastConnectAttemptAt
            end
        end
        checkpoint = 0
        local openStart = os.clock()
        local useHttpFallback = httpFallback.active() or not httpFallback.hasWsApi()
        local socket, openErr
        sessionDiag.serverClose = nil
        if useHttpFallback then
            socket, openErr = httpFallback.open(authData.token)
        else
            socket, openErr = connectWebSocket(wsUrl .. "?token=" .. authData.token)
        end
        sessionDiag.netMs = sessionDiag.netMs + (os.clock() - openStart) * 1000
        if not socket and not useHttpFallback then
            httpFallback.noteWsFailure("WebSocket could not open: " .. tostring(openErr), true)
        end
        if not socket and useHttpFallback then
            httpFallback.diag("fallback_failed", "HTTPS fallback could not open a session", openErr, "connect")
        end
        if not socket then
            lastFailureReason = (useHttpFallback and "HTTPS fallback could not open: " or "WebSocket could not open: ") .. tostring(openErr or "unknown")
            sessionDiag.lastFailWs = not useHttpFallback
            sessionDiag.note("auth ok; " .. lastFailureReason)
            return nil, false, "TRANSIENT"
        end
        sessionDiag.note("auth ok; " .. (useHttpFallback and "HTTPS session" or "WebSocket") .. " open")
        if sharedStore then
            sharedStore.sockets[storeSlot] = socket
        end
        if storeSlot == "default" then
            do
                local genvRef = getGenvSafe()
                if genvRef then
                    genvRef.sentinel_ws = socket
                end
            end
            if shared then
                shared.sentinel_ws = socket
            end
            if _G then
                _G.sentinel_ws = socket
            end
        end
        connectedAt = os.clock()
        local recentErrorReports = {}
        local function sendScriptReport(errMsg, stackTrace)
            local msgStr = tostring(errMsg)
            local nowSec = os.time()
            if recentErrorReports[msgStr] and (nowSec - recentErrorReports[msgStr]) < 3 then
                return
            end
            recentErrorReports[msgStr] = nowSec
            pcall(function()
                if socket then
                    local reportJson = jsonEncode({
                        type = "script_report",
                        level = "error",
                        message = msgStr,
                        stackTrace = tostring(stackTrace or ""),
                    })
                    safeSocketSend(socket, reportJson)
                end
            end)
        end
        task.spawn(function()
            pcall(function()
                local function isHttpSpyName(candidate)
                    if type(candidate) ~= "string" or #candidate > 200 then
                        return false
                    end
                    local lower = candidate:lower()
                    return lower:find("httpspy", 1, true) ~= nil or lower:find("http spy", 1, true) ~= nil or lower:find("http_spy", 1, true) ~= nil
                end
                local spyDetected
                local envList = { getGenvSafe(), _G, shared }
                for idx, envObj in ipairs(envList) do
                    if type(envObj) == "table" and not spyDetected then
                        for idx2, spyGlobal in ipairs({
                            "HttpSpy",
                            "httpspy",
                            "HTTPSpy",
                            "HTTPSPY",
                            "http_spy",
                            "HttpSpyLoaded",
                            "HttpSpy_Loaded",
                        }) do
                            local rawOk, rawVal = pcall(function() return rawget(envObj, spyGlobal) end)
                            if rawOk and rawVal ~= nil then
                                spyDetected = "spy global " .. spyGlobal
                                break
                            end
                        end
                    end
                end
                if spyDetected and socket then
                    local warnJson = jsonEncode({
                        type = "script_report",
                        level = "warn",
                        message = "HTTP spy detected (" .. spyDetected .. ")",
                        stackTrace = "executor " .. tostring(executorName),
                    })
                    safeSocketSend(socket, warnJson)
                end
            end)
        end)
        local function sendPerfReport(totalTimeMs, blockedMs, payloadKb, perfStats)
            if not socket then
                return
            end
            local times = milestoneTimes
            if not (times["connecting"] and times["connected"] and times["script downloaded"]) then
                return
            end
            local function roundMs(val)
                return math.floor((tonumber(val) or 0) + 0.5)
            end
            local devInfo = {}
            pcall(function()
                local userInput = game:GetService("UserInputService")
                local hasTouch, hasKeyboard, hasGamepad = userInput.TouchEnabled, userInput.KeyboardEnabled, userInput.GamepadEnabled
                if game:GetService("GuiService"):IsTenFootInterface() or (hasGamepad and not hasKeyboard and not hasTouch) then
                    devInfo.d = "console"
                elseif hasTouch and not hasKeyboard then
                    devInfo.d = (workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize.X >= 900) and "tablet" or "mobile"
                elseif hasKeyboard then
                    devInfo.d = "pc"
                else
                    devInfo.d = "other"
                end
            end)
            pcall(function()
                devInfo.mem = roundMs(game:GetService("Stats"):GetTotalMemoryUsageMb())
            end)
            local trailParts = {}
            for idx, entry in ipairs(milestoneTrail) do
                trailParts[idx] = entry[1] .. "=" .. roundMs(entry[2])
            end
            local perfJson = jsonEncode({
                type = "perf_report",
                v = 1,
                run = runId,
                rc = isContinuousReconnect,
                t = roundMs(totalTimeMs),
                blk = roundMs(blockedMs),
                kb = payloadKb,
                ex = roundMs(perfStats.execMs),
                dn = perfStats.done,
                st = roundMs(perfStats.stall),
                hz = perfStats.hitches,
                mx = roundMs(perfStats.maxFrame),
                fp = roundMs(perfStats.fps),
                dc = roundMs(perfStats.decPre),
                dr = roundMs(perfStats.decRun),
                ob = roundMs(perfStats.obfMs),
                bl = roundMs(perfStats.base),
                se = roundMs(perfStats.settle),
                nt = sessionDiag.tries,
                nm = roundMs(sessionDiag.netMs),
                kw = roundMs(sessionDiag.keyMs),
                m = {
                    conn0 = roundMs(times["connecting"]),
                    conn1 = roundMs(times["connected"]),
                    dl = roundMs(times["script downloaded"]),
                },
                dev = devInfo,
                tr = table.concat(trailParts, ";"),
            })
            safeSocketSend(socket, perfJson)
        end
        local pendingChunk = nil
        local socketConnections = {}
        pcall(function()
            local ScriptContext = game:GetService("ScriptContext")
            local errorCount = 0
            local errorConn = ScriptContext.Error:Connect(function(errMsg, errStack, errScript)
                if errScript ~= nil then
                    return
                end
                local msgText = tostring(errMsg or "")
                if msgText == "" or msgText:find("[LuaProtect]", 1, true) then
                    return
                end
                errorCount = errorCount + 1
                if errorCount > 25 then
                    return
                end
                sendScriptReport(msgText, tostring(errStack or ""))
            end)
            if errorConn then
                table.insert(socketConnections, errorConn)
            end
        end)
        local function bindSocketEvent(pascalEvent, lowerEvent, callback)
            pcall(function()
                local signal = socket[pascalEvent] or socket[lowerEvent]
                if signal and (typeof(signal) == "RBXScriptSignal" or signal.Connect) then
                    local conn = signal:Connect(callback)
                    if conn then
                        table.insert(socketConnections, conn)
                    end
                end
            end)
            pcall(function()
                if not socket[pascalEvent] and not socket[lowerEvent] then
                    socket[pascalEvent] = callback
                    socket[lowerEvent] = callback
                end
            end)
        end
        local decryptErrorShown = false
        local lastFrameDiag = ""
        markCheckpoint("connected")
        workerQueue.stale = function() return not isSessionActive() end
        local function executeScriptPayload(scriptSrc)
            connectionState.rxAt = os.clock()
            markCheckpoint("script downloaded")
            if scriptSrc:sub(1, 3) == "\239\187\191" then
                scriptSrc = scriptSrc:sub(4)
            end
            if scriptSrc:find("--[=[ ", 1, true) then
                scriptSrc = scriptSrc:gsub("%-%-%[=%[ [^%]]*%]=%]", function(commentBlock)
                    return (commentBlock:gsub("\239\187\191", ""):gsub("\226\128[\139-\143]", ""))
                end)
            end
            if scriptSrc:sub(1, 2) ~= "--" then
                if scriptSrc:sub(1, 1) == "{" then
                    return
                end
                if not decryptErrorShown then
                    decryptErrorShown = true
                    logErrorAndToast("Error: received a payload that could not be decrypted; please re-execute the script.", true)
                    sendScriptReport("Undecryptable payload (session key mismatch" .. (isEnvTampered and ", environment flagged as tampered" or "") .. ", executor " .. tostring(executorName) .. ")" .. lastFrameDiag, "")
                end
                return
            end
            local isKickPayload = scriptSrc:sub(1, 21) == "-- [LuaProtect Kick]\n"
            if isKickPayload then
                if not isSessionActive() then
                    return
                end
                local kickFn, kickErr = loadstring(scriptSrc)
                if not kickFn then
                    logErrorAndToast("Kick payload error: " .. tostring(kickErr))
                    return
                end
                pcall(kickFn)
                return
            end
            if not isSessionActive() then
                return
            end
            local executedSet = (sharedStore and sharedStore.executed[storeSlot])
            if not executedSet and storeSlot == "default" then
                local genvRef = getGenvSafe()
                executedSet = (genvRef and genvRef._luaprotect_executed) or (shared and shared._luaprotect_executed)
            end
            if not executedSet then
                executedSet = {}
                if sharedStore then
                    sharedStore.executed[storeSlot] = executedSet
                end
                if storeSlot == "default" then
                    local genvRef = getGenvSafe()
                    if genvRef then
                        genvRef._luaprotect_executed = executedSet
                    else
                        shared._luaprotect_executed = executedSet
                    end
                end
            end
            if not isSessionActive() then
                return
            end
            local payloadFingerprint = tostring(#scriptSrc) .. ":" .. scriptSrc:sub(1, 256) .. scriptSrc:sub(-256)
            if executedSet[payloadFingerprint] then
                logErrorAndToast("Script already executed in this session; skipping duplicate execution", true)
                return
            end
            local executedCount = 0
            for entryKey in pairs(executedSet) do
                executedCount = executedCount + 1
            end
            if executedCount > 16 then
                for entryKey in pairs(executedSet) do
                    executedSet[entryKey] = nil
                end
            end
            executedSet[payloadFingerprint] = true
            local isBlockedPayload = scriptSrc:sub(1, 23) == "-- [LuaProtect Blocked]"
            local compileHooked, hookReason = false, nil
            if not isAllowedHookExecutor then
                compileHooked, hookReason = isCompileHooked()
            end
            if not compileHooked then
                local nccHooked, nccReason = detectNativeClosureTamper()
                if nccHooked then
                    if not tamperReported then
                        tamperReported = true
                        pcall(function()
                            if socket then
                                safeSocketSend(socket, jsonEncode({
                                    type = "tamper_detection",
                                    reason = tostring(nccReason),
                                    executor = tostring(executorName),
                                }))
                            end
                        end)
                    end
                    if blockOnNccHook then
                        compileHooked, hookReason = true, nccReason
                    end
                end
            end
            if compileHooked then
                logErrorAndToast("Error: the script was not started because your executor (" .. tostring(executorName) .. ") looks like it hooks loadstring. Use a different executor, or tell the script owner if you think this is wrong.", true)
                pcall(function()
                    sendScriptReport("Tamper detected: compile primitive hooked", "reason=" .. tostring(hookReason) .. " executor=" .. tostring(executorName))
                end)
                return
            end
            local compileLock = (function()
                local genvOk, genvObj = pcall(function() return (getgenv and getgenv()) or shared or _G end)
                if not genvOk or type(genvObj) ~= "table" then
                    return nil
                end
                if type(genvObj._lp_compile) ~= "table" then
                    genvObj._lp_compile = { at = 0 }
                end
                return genvObj._lp_compile
            end)()
            if compileLock then
                local lockWaitStart = os.clock()
                while compileLock.busy and os.clock() - compileLock.at < 20 and os.clock() - lockWaitStart < 30 do
                    task.wait(0.05)
                end
                compileLock.busy = true
                compileLock.at = os.clock()
            end
            local execChunkName = "=" .. tostring(scriptName ~= "" and scriptName or "LuaProtect")
            local compileOk, compiledFn, compileErr
            local workerCompileRes = compileInWorker(scriptSrc, execChunkName)
            if workerCompileRes then
                compileOk, compiledFn, compileErr = workerCompileRes.ok, workerCompileRes.fn, workerCompileRes.err
            else
                compileOk, compiledFn, compileErr = pcall(compileFunc or loadstring, scriptSrc, execChunkName)
            end
            if not compileOk then
                compiledFn, compileErr = nil, tostring(compiledFn)
            end
            if compileLock then
                task.wait()
                compileLock.busy = false
            end
            if not isSessionActive() then
                return
            end
            if not compiledFn then
                logErrorAndToast("Loadstring error: " .. tostring(compileErr), true)
                sendScriptReport("Loadstring compilation error: " .. tostring(compileErr), debug and debug.traceback and debug.traceback() or "")
                return
            end
            markCheckpoint("script loaded")
            storageClient.expose()
            local perfState = nil
            if not isBlockedPayload and not perfReported then
                perfReported = true
                local execStart = os.clock()
                local preExecMs, payloadSizeKb, perfClosed = (execStart - bootStartClock) * 1000, math.floor(#scriptSrc / 1024), false
                local baselineFrameMs = 17
                if frameMonitor.n >= 30 then
                    local accumSamples, halfSamples = 0, frameMonitor.n / 2
                    for bucketIdx = 0, 100 do
                        accumSamples = accumSamples + (frameMonitor.base[bucketIdx] or 0)
                        if accumSamples >= halfSamples then
                            baselineFrameMs = math.max(8, bucketIdx * 2 + 1)
                            break
                        end
                    end
                end
                local hitchWarnMs, hitchCritMs = math.max(34, baselineFrameMs * 1.6), math.max(100, baselineFrameMs * 3)
                perfState = {
                    execMs = 0,
                    done = false,
                    stall = 0,
                    hitches = 0,
                    maxFrame = 0,
                    fps = 0,
                    base = baselineFrameMs,
                    settle = 0,
                    decPre = decryptMetrics.ms,
                    decRun = 0,
                    obfMs = 0,
                }
                local frameCount, lastHitchAt, firstFrameElapsed = 0, nil, nil
                local removingConn = nil
                local function finalizePerfReport()
                    if perfClosed then
                        return
                    end
                    perfClosed = true
                    if removingConn then
                        pcall(function()
                            removingConn:Disconnect()
                        end)
                        removingConn = nil
                    end
                    frameMonitor.win = nil
                    if frameMonitor.conn then
                        pcall(function()
                            frameMonitor.conn:Disconnect()
                        end)
                    end
                    local totalExecSec = math.max(0.001, os.clock() - execStart)
                    perfState.fps = frameCount / totalExecSec
                    if lastHitchAt then
                        perfState.settle = (lastHitchAt - execStart) * 1000
                    end
                    if not perfState.done then
                        perfState.execMs = totalExecSec * 1000
                        perfState.decRun = decryptMetrics.ms - perfState.decPre
                    end
                    pcall(sendPerfReport, preExecMs, (firstFrameElapsed or totalExecSec) * 1000, payloadSizeKb, perfState)
                end
                frameMonitor.win = function(frameMs, frameTime)
                    frameCount = frameCount + 1
                    if not firstFrameElapsed then
                        firstFrameElapsed = frameTime - execStart
                        frameMs = firstFrameElapsed * 1000
                    end
                    if frameMs > hitchWarnMs then
                        perfState.stall = perfState.stall + (frameMs - baselineFrameMs)
                        lastHitchAt = frameTime
                    end
                    if frameMs >= hitchCritMs then
                        perfState.hitches = perfState.hitches + 1
                    end
                    if frameMs > perfState.maxFrame then
                        perfState.maxFrame = frameMs
                    end
                end
                pcall(task.delay, 30, finalizePerfReport)
                task.spawn(function()
                    while not perfClosed do
                        task.wait(1)
                        if not isSessionActive() then
                            perfClosed = true
                            frameMonitor.win = nil
                            if removingConn then
                                pcall(function()
                                    removingConn:Disconnect()
                                end)
                                removingConn = nil
                            end
                            break
                        end
                    end
                end)
                pcall(function()
                    removingConn = Players.PlayerRemoving:Connect(function(leavingPlayer)
                        if leavingPlayer == localPlayer then
                            finalizePerfReport()
                        end
                    end)
                end)
                perfState.startedAt = execStart
            end
            local chalTimestamp = tostring(os.time())
            pcall(function()
                local serverTime = workspace:GetServerTimeNow()
                if serverTime and serverTime > 0 then
                    chalTimestamp = tostring(math.floor(serverTime))
                end
            end)
            local nonceAlphabet = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
            local nonceParts = {}
            pcall(function()
                local rng = Random.new()
                for idx = 1, 16 do
                    local charIdx = rng:NextInteger(1, #nonceAlphabet)
                    table.insert(nonceParts, nonceAlphabet:sub(charIdx, charIdx))
                end
            end)
            local nonce = table.concat(nonceParts)
            local sigMsg = tostring(userId) .. "." .. tostring(hwid) .. "." .. chalTimestamp .. "." .. nonce .. "." .. "0" .. "." .. tostring(sessionId) .. "." .. tostring(runId)
            local signature = crypto.hmac(runnerKey, sigMsg)
            if workerCompileRes ~= nil and workerQueue.needed == true then
                pcall(function()
                    safeSocketSend(socket, jsonEncode({ type = "runner_path", worker = true }))
                end)
            end
            local errStr = function(tracebackHandler)
                local errVal = tostring(tracebackHandler)
                if debug and debug.traceback then
                    return debug.traceback(errVal, 2)
                end
                return errVal
            end
            local execOk, execErr
            local workerExecRes = workerCompileRes and runInWorker(compiledFn, errStr, userId, hwid, scriptId, runnerId, sessionId, runId, hostUrl, chalTimestamp, nonce, signature)
            if workerExecRes then
                execOk, execErr = workerExecRes.ok, workerExecRes.err
            else
                execOk, execErr = xpcall(compiledFn, errStr, userId, hwid, scriptId, runnerId, sessionId, runId, hostUrl, chalTimestamp, nonce, signature)
            end
            markCheckpoint("script finished")
            pcall(task.delay, 1, decryptMetrics.gc)
            if perfState and perfState.startedAt then
                perfState.done = true
                perfState.execMs = (os.clock() - perfState.startedAt) * 1000
                perfState.decRun = decryptMetrics.ms - perfState.decPre
                perfState.obfMs = math.max(0, perfState.execMs - perfState.decRun)
            end
            if not isBlockedPayload then
                if not execOk then
                    logErrorAndToast("Execution error: " .. tostring(execErr))
                    local missingGlobalsInfo = ""
                    if tostring(execErr):find("call a nil value", 1, true) then
                        pcall(function()
                            local genvTbl = getGenvSafe() or {}
                            local missingList = {}
                            for idx, globalSym in ipairs({
                                "getgenv",
                                "getrenv",
                                "getfenv",
                                "setfenv",
                                "loadstring",
                                "newcclosure",
                                "hookfunction",
                                "hookmetamethod",
                                "checkcaller",
                                "getgc",
                                "getconnections",
                                "getnamecallmethod",
                                "setreadonly",
                                "request",
                                "http_request",
                                "getrawmetatable",
                                "clonefunction",
                                "cloneref",
                                "gethui",
                            }) do
                                if genvTbl[globalSym] == nil and rawget(_G, globalSym) == nil and _G[globalSym] == nil then
                                    missingList[#missingList + 1] = globalSym
                                end
                            end
                            missingGlobalsInfo = " | executor " .. tostring(executorName) .. " lacks: " .. table.concat(missingList, ",")
                        end)
                    end
                    sendScriptReport(tostring(execErr) .. missingGlobalsInfo, debug and debug.traceback and debug.traceback() or "")
                else
                end
            end
        end
        local function isValidPlaintextPayload(text)
            if type(text) ~= "string" or text == "" then
                return false
            end
            local prefix3 = text:sub(1, 3)
            return prefix3:sub(1, 2) == "--" or prefix3:sub(1, 1) == "{" or prefix3 == "\239\187\191"
        end
        local sec2Transport = {
            keys = {},
            seen = {},
            seenN = 0,
            WINDOW = 120000 * 1024,
        }
        sec2Transport.decrypt = function(frameStr, keyCandidate)
            local derivedKeys = sec2Transport.keys[keyCandidate]
            if not derivedKeys then
                derivedKeys = {
                    enc = blockDecryptor.hexToBytes(crypto.hmac(keyCandidate, "lp2enc|" .. authData.token)),
                    mac = crypto.hmac(keyCandidate, "lp2mac|" .. authData.token),
                }
                sec2Transport.keys[keyCandidate] = derivedKeys
            end
            local rawFrame = blockDecryptor.b64decode(string.sub(frameStr, 2))
            local rawLen = #rawFrame
            if rawLen < 36 then
                return nil, "short"
            end
            local cipherLen = rawLen - 36
            local seqBytes, nonceBytes = string.sub(rawFrame, 1, 8), string.sub(rawFrame, 9, 20)
            local lenLE = string.char(cipherLen % 256, math.floor(cipherLen / 256) % 256, math.floor(cipherLen / 65536) % 256, math.floor(cipherLen / 16777216) % 256)
            local headSlice = string.sub(rawFrame, 21, 20 + math.min(cipherLen, 8192))
            local tailSlice = ""
            if cipherLen > 8192 then
                tailSlice = string.sub(rawFrame, 21 + math.max(8192, cipherLen - 4096), 20 + cipherLen)
            end
            if string.sub(crypto.hmac(derivedKeys.mac, "lp2f" .. seqBytes .. nonceBytes .. lenLE .. headSlice .. tailSlice), 1, 32) ~= blockDecryptor.toHex(string.sub(rawFrame, rawLen - 15, rawLen)) then
                return nil, "tag"
            end
            local s0, s1, s2, s3, s4, s5, s6, s7 = string.byte(seqBytes, 1, 8)
            local seqNum = s0 + s1 * 256 + s2 * 65536 + s3 * 16777216 + (s4 + s5 * 256 + s6 * 65536 + s7 * 16777216) * 4294967296
            if sec2Transport.seen[seqNum] or seqNum + sec2Transport.WINDOW < (sec2Transport.max or 0) then
                return nil, "replay"
            end
            sec2Transport.seen[seqNum] = true
            sec2Transport.seenN = sec2Transport.seenN + 1
            if seqNum > (sec2Transport.max or 0) then
                sec2Transport.max = seqNum
            end
            if sec2Transport.seenN > 256 then
                local cutoffSeq = sec2Transport.max - sec2Transport.WINDOW
                for seenSeq in pairs(sec2Transport.seen) do
                    if seenSeq < cutoffSeq then
                        sec2Transport.seen[seenSeq] = nil
                        sec2Transport.seenN = sec2Transport.seenN - 1
                    end
                end
            end
            return blockDecryptor.chacha(derivedKeys.enc, nonceBytes, string.sub(rawFrame, 1, 20 + cipherLen), 20)
        end
        local decryptFrameInner
        local function decryptFrame(rawFrame)
            local decStart = os.clock()
            local decOk, decResult = decryptFrameInner(rawFrame)
            decryptMetrics.ms = decryptMetrics.ms + (os.clock() - decStart) * 1000
            return decOk, decResult
        end
        decryptFrameInner = function(rawFrame)
            if string.byte(rawFrame, 1) == 126 then
                local candidateKeys = {
                    verifiedRunnerKey or runnerKey,
                    runnerKey,
                    storedKey,
                    runnerConfig.RUNNER_KEY,
                    authData.key,
                    sharedStore and sharedStore.keys[storeSlot] or nil,
                }
                local triedKeys, lastErr = {}, "tag"
                for keyIdx = 1, 6 do
                    local candKey = candidateKeys[keyIdx]
                    if type(candKey) == "string" and candKey ~= "" and not triedKeys[candKey] then
                        triedKeys[candKey] = true
                        local pcallOk, plainOut, decErr = pcall(sec2Transport.decrypt, rawFrame, candKey)
                        if pcallOk and plainOut then
                            if candKey ~= (verifiedRunnerKey or runnerKey) then
                                verifiedRunnerKey = candKey
                            end
                            if not sec2Transport.active then
                                markCheckpoint("transport v2 on")
                            end
                            sec2Transport.active = true
                            return true, plainOut
                        end
                        lastErr = pcallOk and tostring(decErr) or tostring(plainOut)
                        if lastErr == "replay" then
                            break
                        end
                    end
                end
                lastFrameDiag = " [v2 frame " .. tostring(#rawFrame) .. " chars rejected: " .. lastErr .. "]"
                return false, "frame rejected (" .. lastErr .. ")"
            end
            if sec2Transport.active then
                lastFrameDiag = " [legacy frame refused on a sec2 session]"
                return false, "legacy frame refused"
            end
            local legacyOk, legacyRes = pcall(decryptPayloadWithToken, rawFrame, authData.token)
            if legacyOk and isValidPlaintextPayload(legacyRes) then
                return legacyOk, legacyRes
            end
            if #rawFrame > 2000000 then
                return legacyOk, legacyRes
            end
            local triedLegacyKeys = {
                [tostring(verifiedRunnerKey or runnerKey)] = true,
            }
            local fallbackKeys = {
                runnerKey,
                storedKey,
                runnerConfig.RUNNER_KEY,
                authData.key,
                sharedStore and sharedStore.keys[storeSlot] or nil,
            }
            for keyIdx = 1, #fallbackKeys do
                local candKey = fallbackKeys[keyIdx]
                if type(candKey) == "string" and candKey ~= "" and not triedLegacyKeys[candKey] then
                    triedLegacyKeys[candKey] = true
                    local tryOk, tryRes = pcall(hexXorDecrypt, rawFrame, authData.token .. candKey)
                    if tryOk and isValidPlaintextPayload(tryRes) then
                        verifiedRunnerKey = candKey
                        return tryOk, tryRes
                    end
                end
            end
            lastFrameDiag = " [frame " .. tostring(#rawFrame) .. " chars, starts " .. tostring(rawFrame:sub(1, 12)) .. ", keys tried " .. tostring(#fallbackKeys) .. "]"
            return legacyOk, legacyRes
        end
        storageClient.send = function(msgObj)
            local msgJson = jsonEncode(msgObj)
            safeSocketSend(socket, msgJson)
        end
        if next(storageClient.subs) ~= nil then
            task.spawn(storageClient.resubscribe)
        end
        questionHandler.send = function(bcastId, questionText)
            local qJson = jsonEncode({
                type = "broadcast_question",
                broadcastId = tostring(bcastId),
                text = tostring(questionText):sub(1, 200),
            })
            safeSocketSend(socket, qJson)
        end
        pollHandler.send = function(bcastId, optionIdx)
            local vJson = jsonEncode({
                type = "broadcast_vote",
                broadcastId = tostring(bcastId),
                option = tonumber(optionIdx) or 0,
            })
            safeSocketSend(socket, vJson)
        end
        feedbackUI.send = function(rating, comment)
            safeSocketSend(socket, jsonEncode({
                type = "script_review",
                rating = tonumber(rating) or 0,
                comment = tostring(comment or ""):sub(1, 500),
            }))
        end
        feedbackUI.requestOffer = function()
            safeSocketSend(socket, jsonEncode({ type = "review_offer" }))
        end
        ownerChat.send = function(chatText)
            local cJson = jsonEncode({ type = "chat_send", text = tostring(chatText):sub(1, 400) })
            safeSocketSend(socket, cJson)
        end
        ownerChat.requestHistory = function()
            safeSocketSend(socket, jsonEncode({ type = "chat_history" }))
        end
        local function onSocketMessage(rawMsg)
            task.spawn(function()
                local handlerOk, handlerErr = pcall(function()
                    local isJsonFrame = rawMsg:sub(1, 1) == "{"
                    local frameOk, frameData
                    if isJsonFrame then
                        frameOk, frameData = true, rawMsg
                    else
                        frameOk, frameData = decryptFrame(rawMsg)
                    end
                    if not frameOk then
                        local hasExecuted = false
                        pcall(function()
                            hasExecuted = (sharedStore and next(sharedStore.executed[storeSlot] or {}) ~= nil)
                        end)
                        if not hasExecuted and not decryptErrorShown and not tostring(frameData):find("replay", 1, true) then
                            decryptErrorShown = true
                            logErrorAndToast("Error: received data from the server that could not be decrypted; please re-execute the script.", true)
                            sendScriptReport("Undecryptable frame: " .. tostring(frameData) .. lastFrameDiag, "")
                        end
                        return
                    end
                    if frameData:sub(1, 1) == "{" then
                        local jsonOk, evt = pcall(HttpService.JSONDecode, HttpService, frameData)
                        if isJsonFrame and jsonOk and type(evt) == "table" and evt.lp_event == "close_reason" then
                            sessionDiag.serverClose = { code = tonumber(evt.code), reason = tostring(evt.reason or ""):sub(1, 160) }
                            return
                        end
                        if isJsonFrame and not (jsonOk and type(evt) == "table" and (evt.lp_chunk ~= nil or evt.lp_event == "fk_blocks")) then
                            return
                        end
                        if jsonOk and type(evt) == "table" and (evt.lp_event == "superseded" or evt.lp_event == "SUPERSEDED") then
                            sessionSuperseded = true
                            safeSocketClose(socket)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "discord_link_required" then
                            showDiscordLinkUI(evt, function(replyTbl)
                                local replyJson = jsonEncode(replyTbl)
                                safeSocketSend(socket, replyJson)
                            end)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "fk_blocks" then
                            if type(evt.blocks) == "table" then
                                for blockId, blockData in pairs(evt.blocks) do
                                    if type(blockId) == "string" and type(blockData) == "table" and type(blockData.b) == "string" and type(blockData.w) == "string" then
                                        blockData.k = blockDecryptor.sk
                                        blockDecryptor.ct[blockId] = blockData
                                    end
                                end
                                markCheckpoint("download complete")
                            end
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "discord_link_error" then
                            onDiscordLinkError(evt.message)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "discord_linked" then
                            task.spawn(closeDiscordLinkUI, true)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "admin_announcement" then
                            showAnnouncement(evt.title, evt.message, evt.duration, evt.color, evt.prefix, evt.verified, evt.ask, evt.id, evt.poll)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "storage_result" then
                            local pendingReq = storageClient.pending[tostring(evt.id)]
                            if pendingReq then
                                pendingReq.result = evt
                                pendingReq.done = true
                            end
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "storage_change" then
                            if storageClient.dispatch then
                                task.spawn(storageClient.dispatch, evt)
                            end
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "chat_history" then
                            task.spawn(function()
                                pcall(ownerChat.renderHistory, evt.messages)
                            end)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "chat_message" then
                            task.spawn(function()
                                pcall(ownerChat.onOwnerMessage, evt)
                            end)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "review_result" then
                            task.spawn(function()
                                pcall(feedbackUI.onResult, evt)
                            end)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "review_offer_result" then
                            task.spawn(function()
                                pcall(feedbackUI.onOfferResult, evt)
                            end)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "chat_result" then
                            pcall(ownerChat.onSendResult, evt.ok == true, evt.message, evt)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "question_result" then
                            if questionHandler.onResult then
                                pcall(questionHandler.onResult, evt.ok == true, evt.message)
                            end
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "poll_result" then
                            if pollHandler.onResult then
                                pcall(pollHandler.onResult, evt.ok == true, evt.message, evt.option, evt.counts, evt.total)
                            end
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_event == "integrity_challenge" then
                            task.spawn(function()
                                local nonce = tostring(evt.nonce or "")
                                local seed = tostring(evt.seed or "")
                                local tampered = false
                                local tamperReason = ""
                                local chalInput = nonce .. "." .. seed .. "." .. tostring(runId or "") .. "." .. tostring(sessionId or "") .. "." .. (tampered and "1" or "0")
                                local chalKey = runnerKey
                                if sec2Transport.active then
                                    chalKey = crypto.hmac(runnerKey, "lp2int|" .. authData.token)
                                end
                                local chalSig = crypto.hmac(chalKey, chalInput)
                                local chalPayload = jsonEncode({
                                    event = ("integrity_response"),
                                    timestamp = os.time(),
                                    challengeResponse = chalSig,
                                    tampered = tampered,
                                    reason = tamperReason,
                                })
                                pcall(function()
                                    safeSocketSend(socket, chalPayload)
                                end)
                            end)
                            return
                        end
                        if jsonOk and type(evt) == "table" and evt.lp_chunk then
                            connectionState.rxAt = os.clock()
                            if evt.lp_chunk == "s" then
                                pendingChunk = {
                                    id = evt.id,
                                    total = tonumber(evt.total) or 0,
                                    len = tonumber(evt.len) or 0,
                                    parts = {},
                                    raw = (isJsonFrame and evt.raw == true),
                                }
                            elseif evt.lp_chunk == "d" and pendingChunk and evt.id == pendingChunk.id then
                                local chunkSeq = tonumber(evt.seq) or (#pendingChunk.parts + 1)
                                pendingChunk.parts[chunkSeq] = tostring(evt.data or "")
                            elseif evt.lp_chunk == "e" and pendingChunk and evt.id == pendingChunk.id then
                                local assembledPayload = table.concat(pendingChunk.parts)
                                local expectedLen = pendingChunk.len
                                local isRawChunk = pendingChunk.raw
                                pendingChunk = nil
                                if #assembledPayload == expectedLen then
                                    local chunkOk, chunkPlain
                                    if isRawChunk then
                                        chunkOk, chunkPlain = true, assembledPayload
                                    else
                                        chunkOk, chunkPlain = decryptFrame(assembledPayload)
                                    end
                                    if isRawChunk and chunkPlain:sub(1, 1) ~= "{" then
                                        chunkOk = false
                                        chunkPlain = "raw payload is not an event"
                                    end
                                    if chunkOk and chunkPlain:sub(1, 1) == "{" then
                                        local evtOk, chunkEvt = pcall(HttpService.JSONDecode, HttpService, chunkPlain)
                                        if evtOk and type(chunkEvt) == "table" and chunkEvt.lp_event == "fk_blocks" and type(chunkEvt.blocks) == "table" then
                                            for blockId, blockData in pairs(chunkEvt.blocks) do
                                                if type(blockId) == "string" and type(blockData) == "table" and type(blockData.b) == "string" and type(blockData.w) == "string" then
                                                    blockData.k = blockDecryptor.sk
                                                    blockDecryptor.ct[blockId] = blockData
                                                end
                                            end
                                            markCheckpoint("download complete")
                                        end
                                        assembledPayload = nil
                                        chunkPlain = nil
                                    elseif chunkOk then
                                        executeScriptPayload(chunkPlain)
                                        assembledPayload = nil
                                        chunkPlain = nil
                                    else
                                        logErrorAndToast("Chunk decryption error: " .. tostring(chunkPlain))
                                        sendScriptReport("chunked script decryption failed: " .. tostring(chunkPlain), "")
                                    end
                                else
                                    logErrorAndToast("Script download was incomplete; please re-execute the script.", true)
                                    sendScriptReport("chunked script reassembly failed (length mismatch)", "")
                                end
                            end
                            return
                        end
                    end
                    executeScriptPayload(frameData)
                    rawMsg = nil
                    frameData = nil
                end)
                if not handlerOk then
                    logErrorAndToast("Error: could not process data from the server (" .. tostring(handlerErr) .. "); please re-execute the script.", true)
                    sendScriptReport("Frame handler error: " .. tostring(handlerErr) .. lastFrameDiag, "")
                end
            end)
        end
        bindSocketEvent("OnMessage", "onmessage", onSocketMessage)
        local socketClosed = false
        local heartbeatFails = 0
        local onCloseCallback = nil
        heartbeatThread = task.spawn(function()
            while socket and not socketClosed do
                task.wait(30)
                if socketClosed then
                    break
                end
                if not isSessionActive() then
                    safeSocketClose(socket)
                    break
                end
                local hbJson = jsonEncode({ event = "heartbeat", timestamp = os.time() })
                local sendMissing = false
                local hbOk = pcall(function()
                    if not safeSocketSend(socket, hbJson) then
                        sendMissing = true
                    end
                end)
                if sendMissing then
                    break
                end
                if hbOk then
                    heartbeatFails = 0
                else
                    heartbeatFails = heartbeatFails + 1
                    if heartbeatFails >= 2 and onCloseCallback then
                        task.spawn(onCloseCallback)
                        break
                    end
                end
            end
        end)
        local function onSocketClose(codeOrTable, reasonOrTable)
            if socketClosed then
                return
            end
            socketClosed = true
            local genvRef = getGenvSafe()
            if genvRef and type(genvRef._luaprotect_last_connect_attempt) == "number" then
                local lastAttempt = genvRef._luaprotect_last_connect_attempt
                if lastAttempt ~= lastConnectAttemptAt and (os.clock() - lastAttempt) < 3 then
                    sessionSuperseded = true
                end
            end
            local closeCode = tonumber(codeOrTable)
            local closeReason = type(reasonOrTable) == "string" and reasonOrTable or ""
            local function extractCloseMeta(metaObj)
                if type(metaObj) ~= "table" and type(metaObj) ~= "userdata" then
                    return nil, nil
                end
                local extractedCode, extractedReason
                pcall(function()
                    extractedCode = tonumber(metaObj.code or metaObj.Code or metaObj.statusCode or metaObj.status or metaObj.closeCode)
                    extractedReason = metaObj.reason or metaObj.Reason or metaObj.message or metaObj.Message
                end)
                return extractedCode, extractedReason and tostring(extractedReason) or nil
            end
            local codeFromFirst, reasonFromFirst = extractCloseMeta(codeOrTable)
            if codeFromFirst then
                closeCode = codeFromFirst
            end
            if reasonFromFirst and reasonFromFirst ~= "" then
                closeReason = reasonFromFirst
            end
            if not closeCode then
                local codeFromSecond, reasonFromSecond = extractCloseMeta(reasonOrTable)
                closeCode = codeFromSecond or tonumber(reasonOrTable)
                if reasonFromSecond and reasonFromSecond ~= "" then
                    closeReason = reasonFromSecond
                end
            end
            local srvClose = sessionDiag.serverClose
            sessionDiag.serverClose = nil
            if srvClose then
                if not closeCode then
                    closeCode = srvClose.code
                end
                if closeReason == "" and srvClose.reason then
                    closeReason = srvClose.reason
                end
            end
            local uptimeSec = connectedAt and (os.clock() - connectedAt) or 0
            local noCodeOrReason = closeReason == "" and not closeCode
            if closeReason ~= "" then
                lastFailureReason = closeReason
            elseif closeCode then
                lastFailureReason = "closed by server (code " .. tostring(closeCode) .. ")"
            else
                lastFailureReason = "connection dropped after " .. string.format("%.0f", uptimeSec) .. "s with no close code (executor WebSocket or network)"
            end
            sessionDiag.lastFailWs = noCodeOrReason or closeReason:find("transport error", 1, true) ~= nil
            sessionDiag.note((useHttpFallback and "HTTPS session" or "WebSocket") .. " closed after " .. string.format("%.0f", uptimeSec) .. "s: " .. lastFailureReason .. (closeCode and (" [" .. tostring(closeCode) .. "]") or ""))
            if closeCode == 4008 or closeReason:find("Superseded", 1, true) then
                sessionSuperseded = true
            end
            if not useHttpFallback then
                local wsUptime = connectedAt and (os.clock() - connectedAt) or 0
                if closeReason:find("transport error", 1, true) or (noCodeOrReason and wsUptime < 5) then
                    if wsUptime < 5 then
                        rotateWsHost()
                    end
                    httpFallback.noteWsFailure((closeReason ~= "" and closeReason or "dropped with no close code") .. " (after " .. string.format("%.0f", wsUptime) .. "s)")
                elseif wsUptime >= 5 then
                    httpFallback.failStreak = 0
                end
            elseif closeReason:find("poll transport error", 1, true) then
                httpFallback.diag("fallback_failed", closeReason, nil, "running")
            end
            if closeCode == 1012 or closeReason:find("Server restarting", 1, true) then
                lastFailTransient = true
            end
            serverAtCapacity = closeCode == 4013 or closeCode == 4029 or closeReason:find("at capacity", 1, true) ~= nil or closeReason:find("Too many concurrent", 1, true) ~= nil
            if heartbeatThread then
                task.cancel(heartbeatThread)
            end
            pendingChunk = nil
            for idx, conn in ipairs(socketConnections) do
                pcall(function()
                    conn:Disconnect()
                end)
            end
            table.clear(socketConnections)
            safeSocketClose(socket)
            if sharedStore and sharedStore.sockets[storeSlot] == socket then
                sharedStore.sockets[storeSlot] = nil
            end
            do
                local genvRef = getGenvSafe()
                if genvRef and genvRef.sentinel_ws == socket then
                    genvRef.sentinel_ws = nil
                end
            end
            if shared and shared.sentinel_ws == socket then
                shared.sentinel_ws = nil
            end
            if _G and _G.sentinel_ws == socket then
                _G.sentinel_ws = nil
            end
            if connectedAt then
                local aliveSec = os.clock() - connectedAt
                if aliveSec >= MIN_HEALTHY_UPTIME then
                    wasHealthyConnection = true
                end
                connectedAt = nil
            end
            local closeParts = {}
            if codeOrTable ~= nil and type(codeOrTable) == "number" then
                table.insert(closeParts, "code=" .. tostring(codeOrTable))
            end
            if codeOrTable ~= nil and type(codeOrTable) == "string" and codeOrTable ~= "" then
                table.insert(closeParts, "code=" .. codeOrTable)
            end
            if reasonOrTable ~= nil and tostring(reasonOrTable) ~= "" and type(reasonOrTable) ~= "userdata" then
                table.insert(closeParts, "reason=" .. tostring(reasonOrTable))
            end
            local closeSummary = (#closeParts > 0) and (" (" .. table.concat(closeParts, ", ") .. ")") or " (connection dropped, no close code)"
            if isSessionActive() then
            end
        end
        onCloseCallback = onSocketClose
        bindSocketEvent("OnClose", "onclose", onSocketClose)
        local function onSocketError(errArg)
            onSocketClose()
        end
        bindSocketEvent("OnError", "onerror", onSocketError)
        return socket, false
    end

    -- [22] Teleport Handoff, Kick Watcher, Arrival Watchdog & Reconnect Loop

    local continuousSessionEnabled = ((runnerConfig.CONTINUOUS_SESSION ~= nil and runnerConfig.CONTINUOUS_SESSION ~= "") and runnerConfig.CONTINUOUS_SESSION or "0") == "1"
    local handoffRegistered = false
    local function registerTeleportHandoff()
        if not continuousSessionEnabled or handoffRegistered then
            return
        end
        handoffRegistered = true
        local lastErrBody = nil
        for attempt = 1, 5 do
            local ok, respBody, retrySec = signedPostRequest(hostUrl .. "/api/runner-handoff", {
                userId = userId,
                hwid = hwid,
                scriptId = scriptId,
                runnerId = runnerId,
                sessionId = sessionId,
                runId = runId,
            }, false)
            if ok and respBody then
                local decOk, handoffJson = pcall(HttpService.JSONDecode, HttpService, respBody)
                if decOk and handoffJson and handoffJson.token then
                    local reconnectUrl = hostUrl .. "/api/runner-reconnect/" .. scriptId .. "?handoff=" .. tostring(handoffJson.token)
                    local queuedLoader = string.format("local u=%q for i=1,8 do local ok,s=pcall(function() return game:HttpGet(u) end) if ok and type(s)==\"string\" and #s>0 then local f=loadstring(s) if f then return f() end end task.wait(math.min(i*2,10)) end", reconnectUrl)
                    pcall(function()
                        if syn and syn.queue_on_teleport then
                            syn.queue_on_teleport(queuedLoader)
                        elseif queue_on_teleport then
                            queue_on_teleport(queuedLoader)
                        elseif krnl and krnl.queue_on_teleport then
                            krnl.queue_on_teleport(queuedLoader)
                        end
                    end)
                    return
                end
            end
            lastErrBody = tostring(respBody or "")
            if lastErrBody == "SUPERSEDED" or lastErrBody:sub(1, 7) == "BANNED:" then
                handoffRegistered = false
                showWarningOrErrorToast("Teleport handoff not registered: " .. lastErrBody:sub(1, 120))
                return
            end
            if attempt < 5 then
                task.wait(math.max(attempt * 2, tonumber(retrySec) or 0))
            end
        end
        handoffRegistered = false
        showWarningOrErrorToast("Could not register continuous-session handoff: " .. tostring(lastErrBody or "unknown"):sub(1, 120))
    end
    task.spawn(function()
        local guiOk, guiSvc = pcall(function() return game:GetService("GuiService") end)
        if not guiOk or not guiSvc then
            return
        end
        local function isKickMessage(msgArg)
            local lowerMsg = tostring(msgArg or ""):lower()
            if lowerMsg == "" then
                return false
            end
            return lowerMsg:find("idle", 1, true) ~= nil or lowerMsg:find("kicked", 1, true) ~= nil or lowerMsg:find("banned", 1, true) ~= nil or lowerMsg:find("disconnected", 1, true) ~= nil or lowerMsg:find("lost connection", 1, true) ~= nil or lowerMsg:find("error code: 27", 1, true) ~= nil or lowerMsg:find("error code: 26", 1, true) ~= nil
        end
        local function handleGameDisconnect(kickMsg)
            if sessionSuperseded then
                return
            end
            sessionSuperseded = true
            if heartbeatThread then
                pcall(task.cancel, heartbeatThread)
            end
            local activeSock = sharedStore and sharedStore.sockets[storeSlot]
            if not activeSock and storeSlot == "default" then
                local genvRef = getGenvSafe()
                activeSock = (genvRef and genvRef.sentinel_ws) or (shared and shared.sentinel_ws) or (_G and _G.sentinel_ws)
            end
            if activeSock then
                safeSocketClose(activeSock)
            end
            showWarningOrErrorToast("Left the game (" .. tostring(kickMsg) .. "); disconnected from LuaProtect")
        end
        pcall(function()
            local errConn
            errConn = guiSvc.ErrorMessageChanged:Connect(function()
                if not isSessionActive() then
                    pcall(function()
                        errConn:Disconnect()
                    end)
                    return
                end
                local errMsg = ""
                pcall(function()
                    errMsg = guiSvc:GetErrorMessage()
                end)
                if errMsg == "" then
                    pcall(function()
                        errMsg = guiSvc.ErrorMessage
                    end)
                end
                if isKickMessage(errMsg) then
                    handleGameDisconnect(errMsg)
                end
            end)
        end)
    end)
    task.spawn(function()
        task.wait(25)
        local function waitForKeyPrompt()
            while sessionDiag.keyPromptOpen and isSessionActive() and not sessionSuperseded do
                task.wait(1)
            end
        end
        for tryNum = 1, 3 do
            waitForKeyPrompt()
            if not isSessionActive() or sessionSuperseded then
                return
            end
            local hasExecuted = false
            pcall(function()
                hasExecuted = (sharedStore and next(sharedStore.executed[storeSlot] or {}) ~= nil)
            end)
            if hasExecuted then
                return
            end
            local rxWaitSec = 0
            while connectionState.rxAt and os.clock() - connectionState.rxAt < 90 and rxWaitSec < 180 and isSessionActive() and not sessionSuperseded do
                task.wait(5)
                rxWaitSec = rxWaitSec + 5
                pcall(function()
                    hasExecuted = (sharedStore and next(sharedStore.executed[storeSlot] or {}) ~= nil)
                end)
                if hasExecuted then
                    return
                end
            end
            local activeSock = sharedStore and sharedStore.sockets[storeSlot]
            if not activeSock then
                local sockWaitSec = 0
                while not (sharedStore and sharedStore.sockets[storeSlot]) and not sessionDiag.gaveUp and sockWaitSec < 60 and isSessionActive() and not sessionSuperseded do
                    task.wait(5)
                    sockWaitSec = sockWaitSec + 5
                end
                waitForKeyPrompt()
                local sockWaitSec2 = 0
                while not (sharedStore and sharedStore.sockets[storeSlot]) and not sessionDiag.gaveUp and sockWaitSec2 < 30 and isSessionActive() and not sessionSuperseded do
                    task.wait(2)
                    sockWaitSec2 = sockWaitSec2 + 2
                end
                activeSock = sharedStore and sharedStore.sockets[storeSlot]
            end
            if not activeSock then
                if not sessionDiag.gaveUp then
                    logErrorAndToast("Could not start the script. Check your connection, then re-execute it.")
                end
                return
            end
            if tryNum == 3 then
                logErrorAndToast("Connected, but the server never delivered the script. Re-execute it; if this keeps happening, tell the script owner.")
                return
            end
            logErrorAndToast("Connected, but the script has not arrived yet - reconnecting (try " .. tryNum .. "/2)")
            safeSocketClose(activeSock)
            task.wait(20)
        end
    end)
    task.spawn(function()
        local loopOk, loopErr = pcall(function()
            local failCount = 0
            local capacityRetries = 0
            local shedRetries = 0
            local skipBackoff = false
            local useExtendedRetries = false
            local isReconnectMode = isContinuousReconnect
            while isSessionActive() do
                local currentSock = (sharedStore and sharedStore.sockets[storeSlot])
                if not currentSock and storeSlot == "default" then
                    currentSock = (getGenvSafe() and getGenvSafe().sentinel_ws) or (shared and shared.sentinel_ws) or (_G and _G.sentinel_ws)
                end
                if currentSock then
                    task.wait(1)
                else
                    if wasHealthyConnection then
                        failCount = 0
                        wasHealthyConnection = false
                        useExtendedRetries = true
                    end
                    local reconnectFlag = isReconnectMode
                    if reconnectFlag and not isContinuousReconnect and sharedStore then
                        local hasExecuted = false
                        pcall(function()
                            hasExecuted = next(sharedStore.executed[storeSlot] or {}) ~= nil
                        end)
                        reconnectFlag = hasExecuted
                    end
                    local didCapacityWait = false
                    if serverAtCapacity then
                        serverAtCapacity = false
                        didCapacityWait = true
                        capacityRetries = capacityRetries + 1
                        if capacityRetries > MAX_CAPACITY_RETRIES then
                            logErrorAndToast("The server is busy and could not be reached after several attempts. Please re-execute the script in a minute.")
                            break
                        end
                        local capDelay = math.min(CAPACITY_BASE_DELAY * (2 ^ (capacityRetries - 1)), 120)
                        capDelay = capDelay * (0.75 + math.random() * 0.5) + math.random() * 5
                        showWarningOrErrorToast("Server busy - retrying in " .. string.format("%.0f", capDelay) .. "s...")
                        cancellableWait(capDelay)
                    else
                        failCount = failCount + 1
                        if failCount > ((useExtendedRetries or lastFailTransient) and EXTENDED_MAX_RETRIES or BASE_MAX_RETRIES) and not httpFallback.active() and httpFallback.requestFn() and not sessionSuperseded and (sessionDiag.lastFailWs or tostring(lastFailureReason or ""):find("transport error", 1, true)) then
                            httpFallback.failStreak = 1
                            httpFallback.noteWsFailure()
                            failCount = math.max(0, BASE_MAX_RETRIES - 1)
                        end
                        if failCount > ((useExtendedRetries or lastFailTransient) and EXTENDED_MAX_RETRIES or BASE_MAX_RETRIES) then
                            if not sessionSuperseded and isSessionActive() then
                                local hasRequiredApis = ((syn and syn.request) or request or http_request or (http and http.request)) ~= nil and ((WebSocket and (WebSocket.connect or WebSocket.new)) or websocket or (syn and syn.websocket)) ~= nil
                                local scriptWasRunning = false
                                pcall(function()
                                    scriptWasRunning = sharedStore ~= nil and next(sharedStore.executed[storeSlot] or {}) ~= nil
                                end)
                                httpFallback.diag("gave_up", lastFailureReason or "no attempt reached the server", "retries " .. tostring(failCount) .. (scriptWasRunning and ", script was running" or ", script not started") .. (httpFallback.active() and ", on HTTPS fallback" or "") .. " | " .. table.concat(sessionDiag.trail, " | "), scriptWasRunning and "running" or "connect")
                                if hasRequiredApis and scriptWasRunning then
                                    if not sessionDiag.slowReconnectWarned then
                                        sessionDiag.slowReconnectWarned = true
                                        showWarningOrErrorToast("Reconnecting to LuaProtect... the script keeps running.")
                                    end
                                    failCount = EXTENDED_MAX_RETRIES
                                    useExtendedRetries = true
                                    sessionDiag.keepTrying = true
                                elseif hasRequiredApis then
                                    logErrorAndToast("Could not connect to the server. The script was not started; please re-execute it.")
                                else
                                    logErrorAndToast("Your executor is missing features LuaProtect needs. Try a supported executor (Delta, Wave, Synapse, Krnl, Fluxus, Swift, Macsploit).", true)
                                end
                            end
                            if not sessionDiag.keepTrying then
                                sessionDiag.gaveUp = true
                                break
                            end
                            sessionDiag.keepTrying = false
                        end
                    end
                    if httpFallback.skipDelay then
                        httpFallback.skipDelay = false
                        failCount = math.max(0, failCount - 1)
                    elseif skipBackoff then
                        skipBackoff = false
                    elseif not didCapacityWait and (failCount > 1 or isReconnectMode) then
                        local backoffDelay = math.max(1.5, math.min(MIN_RETRY_DELAY * (2 ^ (failCount - 1)), (lastFailTransient and not isReconnectMode) and 5 or MAX_RETRY_DELAY))
                        backoffDelay = backoffDelay * (0.75 + math.random() * 0.5) + math.random() * 3
                        cancellableWait(backoffDelay)
                    end
                    if not isSessionActive() then
                        break
                    end
                    local connOk, isFatal, failKind = connectAndRun(reconnectFlag)
                    lastFailTransient = (not connOk) and failKind == "TRANSIENT"
                    if (not connOk) and failKind == "SHED" then
                        shedRetries = shedRetries + 1
                        if shedRetries <= 60 then
                            failCount = math.max(0, failCount - 1)
                            skipBackoff = true
                        end
                    elseif connOk then
                        shedRetries = 0
                    end
                    if isFatal then
                        break
                    end
                    if connOk then
                        isReconnectMode = true
                        sessionDiag.slowReconnectWarned = false
                        registerTeleportHandoff()
                        if storeSlot == "default" then
                            local genvRef = getGenvSafe()
                            if genvRef then
                                genvRef.sentinel_auth_passed = true
                            elseif shared then
                                shared.sentinel_auth_passed = true
                            end
                        end
                    end
                end
            end
            local finalSocket = (sharedStore and sharedStore.sockets[storeSlot])
            local finalGenv = getGenvSafe()
            if not finalSocket and storeSlot == "default" then
                finalSocket = (finalGenv and finalGenv.sentinel_ws) or (shared and shared.sentinel_ws) or (_G and _G.sentinel_ws)
            end
            local shouldCloseFinal = false
            if sharedStore and sharedStore.sockets[storeSlot] == finalSocket then
                shouldCloseFinal = true
                sharedStore.sockets[storeSlot] = nil
            end
            if finalGenv and finalGenv.sentinel_ws == finalSocket then
                shouldCloseFinal = true
                finalGenv.sentinel_ws = nil
            end
            if shared and shared.sentinel_ws == finalSocket then
                shouldCloseFinal = true
                shared.sentinel_ws = nil
            end
            if _G and _G.sentinel_ws == finalSocket then
                shouldCloseFinal = true
                _G.sentinel_ws = nil
            end
            if not sessionSuperseded and shouldCloseFinal then
                safeSocketClose(finalSocket)
            end
            if heartbeatThread then
                task.cancel(heartbeatThread)
            end
        end)
        if not loopOk then
            logErrorAndToast("Internal error: " .. tostring(loopErr) .. " - please re-execute the script.")
        end
    end)
end, function(xpcallErr) return xpcallErr end)
if not mainOk then
    reportFatalError(mainErr)
end
