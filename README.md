local P,U,R,L,T,H=game:GetService("Players"),game:GetService("UserInputService"),game:GetService("RunService"),game:GetService("Lighting"),game:GetService("TeleportService"),game:GetService("HttpService")
local plr,pGui=P.LocalPlayer,P.LocalPlayer:WaitForChild("PlayerGui")
local par=pGui;pcall(function()if gethui and gethui()then par=gethui()end end)
if par:FindFirstChild("CatSittingHub")then par.CatSittingHub:Destroy()end
local F="CatHubCfg.json"
local cfg={lang="vi",col="Cyan",wsOn=false,ws=16,avoid=false,ePlr=false,eEnt=false,bright=false,quest=false,cat=false,mail=false,cook=false,replay=false}
pcall(function()if isfile and readfile and isfile(F)then local d=H:JSONDecode(readfile(F));if type(d)=="table"then for k,v in pairs(d)do if cfg[k]~=nil then cfg[k]=v end end end end end)
local function save()pcall(function()if writefile then writefile(F,H:JSONEncode(cfg))end end)end

local PALS={
	{id="Cyan",vi="Cyan",en="Cyan",bg=Color3.fromRGB(16,20,30),pn=Color3.fromRGB(24,30,44),cd=Color3.fromRGB(32,40,58),ac=Color3.fromRGB(35,215,255),tx=Color3.fromRGB(242,248,255)},
	{id="Green",vi="Xanh lá",en="Green",bg=Color3.fromRGB(14,24,17),pn=Color3.fromRGB(20,34,24),cd=Color3.fromRGB(28,46,33),ac=Color3.fromRGB(80,235,125),tx=Color3.fromRGB(242,255,246)},
	{id="Red",vi="Đỏ",en="Red",bg=Color3.fromRGB(25,15,18),pn=Color3.fromRGB(36,21,25),cd=Color3.fromRGB(48,28,34),ac=Color3.fromRGB(255,80,100),tx=Color3.fromRGB(255,244,246)},
	{id="Gold",vi="Vàng",en="Gold",bg=Color3.fromRGB(25,21,13),pn=Color3.fromRGB(36,30,18),cd=Color3.fromRGB(48,40,24),ac=Color3.fromRGB(255,205,65),tx=Color3.fromRGB(255,250,240)},
	{id="Violet",vi="Tím",en="Violet",bg=Color3.fromRGB(20,15,28),pn=Color3.fromRGB(28,21,40),cd=Color3.fromRGB(38,29,54),ac=Color3.fromRGB(185,110,255),tx=Color3.fromRGB(248,242,255)},
}
local function pal()for _,x in ipairs(PALS)do if x.id==cfg.col then return x end end;return PALS[1]end
local TXT={
	vi={title="7 Day Cat-sitting",t1="Chơi",t2="ESP",t3="Sáng",t4="Hỗ trợ",t5="Màu",t6="Cài đặt",ws="Tốc độ",spd="Độ chạy",avoid="Tránh quái",ePlr="ESP Người",eEnt="ESP Vật thể",rst="Reset ESP",bright="Full bright",quest="Auto nhiệm vụ",cat="Auto mèo",mail="Auto thư",cook="Auto nấu/ăn",replay="Auto chơi lại",rejoin="Vào lại",lobby="Về sảnh",respawn="Hồi sinh",del="Xoá menu",tp="Dịch chuyển",tpPh="Tên...",lang="VN/EN",save="Lưu",clr="Xoá lưu"},
	en={title="7 Day Cat-sitting",t1="Player",t2="ESP",t3="Bright",t4="Support",t5="Color",t6="Settings",ws="WalkSpeed",spd="Speed",avoid="Avoid",ePlr="Player ESP",eEnt="Entity ESP",rst="Reset ESP",bright="Full bright",quest="Auto Quest",cat="Auto Cat",mail="Auto Mail",cook="Auto Cook",replay="Auto Replay",rejoin="Rejoin",lobby="Lobby",respawn="Respawn",del="Destroy",tp="Teleport",tpPh="Name...",lang="EN/VN",save="Save",clr="Clear"}
}
local function L(k)return(TXT[cfg.lang]or TXT.vi)[k]or k end
local W={
	mail={"mail","letter","mailbox","envelope","parcel","package","post","thư","thu"},
	eat={"cook","stove","oven","pan","pot","food","meal","eat","feed","bowl","fridge","dish","nấu","ăn"},
	poop={"poop","mess","litter","clean","dirt","dọn","phân"},
	cat={"laser","pointer","toy","yarn","feather","wand","cat","kitten","pet","mèo","chơi"},
	light={"light","lamp","power","breaker","switch","bulb","điện","đèn"},
}

local function isPC(m)for _,p in ipairs(P:GetPlayers())do if p.Character and(m==p.Character or m:IsDescendantOf(p.Character))then return true end end;return false end
local function adOf(o)
	if o:IsA("Model")then if o.PrimaryPart and o.PrimaryPart:IsA("BasePart")then return o.PrimaryPart end;local h=o:FindFirstChild("HumanoidRootPart");if h and h:IsA("BasePart")then return h end;for _,d in ipairs(o:GetDescendants())do if d:IsA("BasePart")then return d end end
	elseif o:IsA("BasePart")then return o end
end
local function pStr(o)local t,c={},o;for _=1,5 do if not c or c==workspace then break end;table.insert(t,c.Name);c=c.Parent end;return string.lower(table.concat(t," "))end
local function hasW(s,a)for _,w in ipairs(a)do if string.find(s,w,1,true)then return true end end;return false end
local espM={}
local function clrEsp()for k,v in pairs(espM)do if v.hl then v.hl:Destroy()end;if v.bb then v.bb:Destroy()end;espM[k]=nil end end
local function upEsp(k,m,ad,tag,ac)
	if not(m and m.Parent and ad and ad.Parent)then return end
	local c=espM[k];if c and c.hl and c.hl.Parent and c.bb and c.bb.Parent then c.hl.Adornee,c.hl.FillColor,c.bb.Adornee,c.tag=m,ac,ad,tag;if c.lbl then c.lbl.TextColor3=ac end;return end
	local hl=Instance.new("Highlight");hl.Adornee,hl.FillColor,hl.OutlineColor,hl.FillTransparency,hl.DepthMode,hl.Parent=m,ac,Color3.new(1,1,1),0.6,Enum.HighlightDepthMode.AlwaysOnTop,m
	local bb=Instance.new("BillboardGui");bb.Adornee,bb.Size,bb.StudsOffset,bb.AlwaysOnTop,bb.Parent=ad,UDim2.new(0,130,0,22),Vector3.new(0,2.8,0),true,ad
	local lbl=Instance.new("TextLabel");lbl.Size,lbl.BackgroundColor3,lbl.BackgroundTransparency,lbl.TextColor3,lbl.Font,lbl.TextSize,lbl.TextScaled,lbl.Text,lbl.Parent=UDim2.new(1,0,1,0),Color3.fromRGB(16,18,28),0.2,ac,Enum.Font.GothamBold,10,true,tag,bb
	Instance.new("UICorner",lbl).CornerRadius=UDim.new(0,5);espM[k]={hl=hl,bb=bb,lbl=lbl,ad=ad,tag=tag}
end
local function refEsp()
	local ac,keep=pal().ac,{}
	if cfg.ePlr then for _,p in ipairs(P:GetPlayers())do if p~=plr and p.Character then local ad=adOf(p.Character);if ad then local k="p_"..p.UserId;keep[k]=true;upEsp(k,p.Character,ad,p.DisplayName,ac)end end end end
	if cfg.eEnt then local n=0;for _,o in ipairs(workspace:GetChildren())do if n>=40 then break end;if o~=workspace and o~=workspace.CurrentCamera and not isPC(o)and o:IsA("Model")then local ad=adOf(o);if ad then local mx=math.max(ad.Size.X,ad.Size.Y,ad.Size.Z);if o:FindFirstChildOfClass("Humanoid")or(mx>=1.2 and mx<=30)then local k="e_"..o:GetDebugId();keep[k]=true;upEsp(k,o,ad,o.Name,ac);n+=1 end end end end end
	local hrp=plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
	for k,v in pairs(espM)do if not keep[k]or not(v.ad and v.ad.Parent)then if v.hl then v.hl:Destroy()end;if v.bb then v.bb:Destroy()end;espM[k]=nil elseif hrp and v.lbl then v.lbl.Text=v.tag.." ["..math.floor((v.ad.Position-hrp.Position).Magnitude+0.5).."m]" end end
end

local oldL={Ambient=L.Ambient,OutdoorAmbient=L.OutdoorAmbient,Brightness=L.Brightness,GlobalShadows=L.GlobalShadows,FogEnd=L.FogEnd,ClockTime=L.ClockTime}
local function appL()if cfg.bright then L.Ambient,L.OutdoorAmbient,L.Brightness,L.GlobalShadows,L.FogEnd,L.ClockTime=Color3.new(1,1,1),Color3.new(1,1,1),3,false,100000,14 else for k,v in pairs(oldL)do L[k]=v end end end
local function tp(hrp,pos)if hrp and not hrp.Anchored then pcall(function()hrp.AssemblyLinearVelocity,hrp.AssemblyAngularVelocity,hrp.CFrame=Vector3.zero,Vector3.zero,CFrame.new(pos)end)end end
local function fireN(ws,hrp)
	for _,d in ipairs(workspace:GetDescendants())do
		if d:IsA("ProximityPrompt")and d.Enabled and d.Parent then local ad=adOf(d.Parent);if ad and hasW(string.lower(d.Name.." "..d.ObjectText.." "..d.ActionText.." "..pStr(d)),ws)then if(ad.Position-hrp.Position).Magnitude>6 then tp(hrp,ad.Position+Vector3.new(0,2.5,0))end;pcall(function()d.RequiresLineOfSight=false;if fireproximityprompt then fireproximityprompt(d)end end);return true end
		elseif d:IsA("ClickDetector")and d.Parent then local ad=adOf(d.Parent);if ad and hasW(string.lower(d.Name.." "..pStr(d)),ws)then if(ad.Position-hrp.Position).Magnitude>6 then tp(hrp,ad.Position+Vector3.new(0,2.5,0))end;pcall(function()if fireclickdetector then fireclickdetector(d)end end);return true end
	end;return false
end
local function playC(hrp)
	for _,o in ipairs(workspace:GetDescendants())do if(o:IsA("Model")or o:IsA("BasePart"))and not isPC(o)then local n=string.lower(o.Name);if string.find(n,"cat",1,true)or string.find(n,"mèo",1,true)then local ad=adOf(o);if ad and(ad.Position-hrp.Position).Magnitude>6 then tp(hrp,ad.Position+Vector3.new(0,2,2.5))end;break end end end
	pcall(function()local ch,bp=plr.Character,plr:FindFirstChild("Backpack");for _,b in ipairs({ch,bp})do if b then for _,t in ipairs(b:GetChildren())do if t:IsA("Tool")and hasW(string.lower(t.Name),W.cat)then local h=ch and ch:FindFirstChildOfClass("Humanoid");if h and t.Parent~=ch then h:EquipTool(t)end;t:Activate();return end end end end end)
end
local function drag(f,h)
	h=h or f;local act,io,sP,fP,mv=false,nil,nil,nil,false
	h.InputBegan:Connect(function(i)if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then act,mv,sP,fP=true,false,i.Position,f.Position;i.Changed:Connect(function()if i.UserInputState==Enum.UserInputState.End then act=false end end)end end)
	h.InputChanged:Connect(function(i)if i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch then io=i end end)
	U.InputChanged:Connect(function(i)if act and i==io then local d=i.Position-sP;if d.Magnitude>4 then mv=true end;f.Position=UDim2.new(fP.X.Scale,fP.X.Offset+d.X,fP.Y.Scale,fP.Y.Offset+d.Y)end end)
	return function()return mv end
end
local function mk(c,pr,pa)local o=Instance.new(c);for k,v in pairs(pr or{})do o[k]=v end;if pa then o.Parent=pa end;return o end
local function cr(o,r)mk("UICorner",{CornerRadius=UDim.new(0,r)},o)end

local p0=pal()
local gui=mk("ScreenGui",{Name="CatSittingHub",ResetOnSpawn=false,IgnoreGuiInset=true,ZIndexBehavior=Enum.ZIndexBehavior.Sibling,DisplayOrder=1000},par)
local mBtn=mk("TextButton",{Size=UDim2.new(0,48,0,48),Position=UDim2.new(0.05,0,0.22,0),BackgroundColor3=Color3.fromRGB(18,22,26),Text="Menu",TextColor3=Color3.fromRGB(92,214,92),Font=Enum.Font.GothamBold,TextSize=11,ZIndex=70},gui);cr(mBtn,999);mk("UIStroke",{Color=Color3.fromRGB(92,214,92),Thickness=1.5},mBtn)

local win=mk("Frame",{Size=UDim2.new(0,420,0,250),Position=UDim2.new(0.5,-210,0.5,-125),BackgroundColor3=p0.bg,BorderSizePixel=0,ZIndex=40},gui);cr(win,12);local wSt=mk("UIStroke",{Color=p0.ac,Thickness=1.5},win)
local top=mk("Frame",{Size=UDim2.new(1,0,0,32),BackgroundColor3=p0.pn,BorderSizePixel=0,ZIndex=41},win);cr(top,12)
local tLbl=mk("TextLabel",{Size=UDim2.new(1,-64,1,0),Position=UDim2.new(0,10,0,0),BackgroundTransparency=1,TextXAlignment=Enum.TextXAlignment.Left,Text=L("title"),TextColor3=p0.tx,Font=Enum.Font.GothamBold,TextSize=12,ZIndex=42},top)
local hideB=mk("TextButton",{Size=UDim2.new(0,22,0,22),Position=UDim2.new(1,-28,0.5,-11),BackgroundColor3=p0.cd,Text="-",TextColor3=p0.tx,Font=Enum.Font.GothamBold,TextSize=14,ZIndex=43},top);cr(hideB,6)
local tFrm=mk("ScrollingFrame",{Size=UDim2.new(0,104,1,-42),Position=UDim2.new(0,8,0,37),BackgroundColor3=p0.pn,BorderSizePixel=0,ScrollBarThickness=2,AutomaticCanvasSize=Enum.AutomaticSize.Y,CanvasSize=UDim2.new(0,0,0,0),ZIndex=41},win);cr(tFrm,8);mk("UIListLayout",{Padding=UDim.new(0,4)},tFrm);mk("UIPadding",{PaddingTop=UDim.new(0,6),PaddingBottom=UDim.new(0,6),PaddingLeft=UDim.new(0,6),PaddingRight=UDim.new(0,6)},tFrm)
local bFrm=mk("Frame",{Size=UDim2.new(1,-122,1,-42),Position=UDim2.new(0,116,0,37),BackgroundColor3=p0.pn,BorderSizePixel=0,ZIndex=41},win);cr(bFrm,8)

local pgs,tBs,refs,cTab={},{},{},"1"
local function openT(k)cTab=k;local p=pal();for id,pg in pairs(pgs)do pg.Visible=(id==k)end;for id,b in pairs(tBs)do local on=(id==k);b.BackgroundColor3=on and p.ac or p.cd;b.TextColor3=on and Color3.fromRGB(10,14,22)or p.tx end end
local function refUI()
	local p=pal();win.BackgroundColor3,wSt.Color,top.BackgroundColor3,tLbl.Text,tLbl.TextColor3,hideB.BackgroundColor3,hideB.TextColor3,tFrm.BackgroundColor3,bFrm.BackgroundColor3=p.bg,p.ac,p.pn,L("title"),p.tx,p.cd,p.tx,p.pn,p.pn
	for i=1,6 do tBs[tostring(i)].Text=L("t"..i) end;for _,fn in ipairs(refs)do fn(p)end;openT(cTab);refEsp()
end
for i,k in ipairs({"1","2","3","4","5","6"})do
	local tb=mk("TextButton",{Size=UDim2.new(1,0,0,29),LayoutOrder=i,BackgroundColor3=p0.cd,Text=k,TextColor3=p0.tx,Font=Enum.Font.GothamBold,TextSize=11,ZIndex=42},tFrm);cr(tb,7);tBs[k]=tb
	local pg=mk("ScrollingFrame",{Size=UDim2.new(1,-10,1,-10),Position=UDim2.new(0,5,0,5),BackgroundTransparency=1,ScrollBarThickness=2,AutomaticCanvasSize=Enum.AutomaticSize.Y,CanvasSize=UDim2.new(0,0,0,0),Visible=false,ZIndex=42},bFrm);mk("UIListLayout",{Padding=UDim.new(0,5)},pg);pgs[k]=pg
	tb.MouseButton1Click:Connect(function()openT(k)end)
end

local function tog(pa,k,g,s)
	local r=mk("TextButton",{Size=UDim2.new(1,0,0,33),BackgroundColor3=p0.cd,Text="",ZIndex=43},pa);cr(r,7)
	local l=mk("TextLabel",{Size=UDim2.new(1,-56,1,0),Position=UDim2.new(0,8,0,0),BackgroundTransparency=1,TextXAlignment=Enum.TextXAlignment.Left,Text=L(k),TextColor3=p0.tx,Font=Enum.Font.GothamBold,TextSize=11,ZIndex=44},r)
	local pi=mk("Frame",{Size=UDim2.new(0,36,0,18),Position=UDim2.new(1,-44,0.5,-9),BorderSizePixel=0,ZIndex=44},r);cr(pi,999)
	local kn=mk("Frame",{Size=UDim2.new(0,13,0,13),BorderSizePixel=0,ZIndex=45},pi);cr(kn,999)
	local function pt(p)r.BackgroundColor3,l.Text,l.TextColor3=p.cd,L(k),p.tx;local on=g();pi.BackgroundColor3=on and p.ac or Color3.fromRGB(60,68,88);kn.Position=on and UDim2.new(1,-16,0.5,-6.5)or UDim2.new(0,3,0.5,-6.5)end
	r.MouseButton1Click:Connect(function()s(not g());pt(pal())end);table.insert(refs,pt);pt(p0)
end
local function act(pa,k,cb)local b=mk("TextButton",{Size=UDim2.new(1,0,0,31),BackgroundColor3=p0.cd,Text=L(k),TextColor3=p0.tx,Font=Enum.Font.GothamBold,TextSize=11,ZIndex=43},pa);cr(b,7);b.MouseButton1Click:Connect(cb);table.insert(refs,function(p)b.BackgroundColor3,b.Text,b.TextColor3=p.cd,L(k),p.tx end);return b end

tog(pgs["1"],"wsOn",function()return cfg.wsOn end,function(v)cfg.wsOn=v end)
local spC=mk("Frame",{Size=UDim2.new(1,0,0,48),BackgroundColor3=p0.cd,BorderSizePixel=0,ZIndex=43},pgs["1"]);cr(spC,7)
local spL=mk("TextLabel",{Size=UDim2.new(0.6,-8,0,18),Position=UDim2.new(0,8,0,4),BackgroundTransparency=1,TextXAlignment=Enum.TextXAlignment.Left,Text=L("spd"),TextColor3=p0.tx,Font=Enum.Font.GothamBold,TextSize=11,ZIndex=44},spC)
local spV=mk("TextLabel",{Size=UDim2.new(0.4,-8,0,18),Position=UDim2.new(0.6,0,0,4),BackgroundTransparency=1,TextXAlignment=Enum.TextXAlignment.Right,Text=tostring(cfg.ws),TextColor3=p0.ac,Font=Enum.Font.GothamBold,TextSize=11,ZIndex=44},spC)
local trk=mk("Frame",{Size=UDim2.new(1,-16,0,8),Position=UDim2.new(0,8,0,29),BackgroundColor3=p0.pn,BorderSizePixel=0,ZIndex=44},spC);cr(trk,999)
local fl=mk("Frame",{Size=UDim2.new((cfg.ws-1)/79,0,1,0),BackgroundColor3=p0.ac,BorderSizePixel=0,ZIndex=45},trk);cr(fl,999)
local sld=false;local function setSX(x)if trk.AbsoluteSize.X<=0 then return end;local a=math.clamp((x-trk.AbsolutePosition.X)/trk.AbsoluteSize.X,0,1);cfg.ws=math.clamp(math.floor(1+a*79+0.5),1,80);fl.Size,spV.Text=UDim2.new((cfg.ws-1)/79,0,1,0),tostring(cfg.ws)end
trk.InputBegan:Connect(function(i)if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then sld=true;setSX(i.Position.X)end end)
U.InputEnded:Connect(function(i)if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then sld=false end end)
U.InputChanged:Connect(function(i)if sld and(i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch)then setSX(i.Position.X)end end)
table.insert(refs,function(p)spC.BackgroundColor3,spL.Text,spL.TextColor3,spV.TextColor3,trk.BackgroundColor3,fl.BackgroundColor3,fl.Size,spV.Text=p.cd,L("spd"),p.tx,p.ac,p.pn,p.ac,UDim2.new((cfg.ws-1)/79,0,1,0),tostring(cfg.ws)end)
tog(pgs["1"],"avoid",function()return cfg.avoid end,function(v)cfg.avoid=v end)

tog(pgs["2"],"ePlr",function()return cfg.ePlr end,function(v)cfg.ePlr=v;refEsp()end)
tog(pgs["2"],"eEnt",function()return cfg.eEnt end,function(v)cfg.eEnt=v;refEsp()end)
act(pgs["2"],"rst",function()clrEsp();refEsp()end)
tog(pgs["3"],"bright",function()return cfg.bright end,function(v)cfg.bright=v;appL()end)

tog(pgs["4"],"quest",function()return cfg.quest end,function(v)cfg.quest=v end)
tog(pgs["4"],"cat",function()return cfg.cat end,function(v)cfg.cat=v end)
tog(pgs["4"],"mail",function()return cfg.mail end,function(v)cfg.mail=v end)
tog(pgs["4"],"cook",function()return cfg.cook end,function(v)cfg.cook=v end)
tog(pgs["4"],"replay",function()return cfg.replay end,function(v)cfg.replay=v end)
act(pgs["4"],"rejoin",function()pcall(function()T:TeleportToPlaceInstance(game.PlaceId,game.JobId,plr)end)end)
act(pgs["4"],"lobby",function()local hrp=plr.Character and plr.Character:FindFirstChild("HumanoidRootPart");if hrp then for _,o in ipairs(workspace:GetDescendants())do if(o:IsA("BasePart")or o:IsA("Model"))and string.find(string.lower(o.Name),"lobby",1,true)then local ad=adOf(o);if ad then tp(hrp,ad.Position+Vector3.new(0,3,0));break end end end end end)

for _,co in ipairs(PALS)do
	local cb=mk("TextButton",{Size=UDim2.new(1,0,0,29),BackgroundColor3=p0.cd,Text=(cfg.lang=="vi")and co.vi or co.en,TextColor3=co.ac,Font=Enum.Font.GothamBold,TextSize=11,ZIndex=43},pgs["5"]);cr(cb,7)
	cb.MouseButton1Click:Connect(function()cfg.col=co.id;refUI()end)
	table.insert(refs,function(p)local on=(cfg.col==co.id);cb.Text=(cfg.lang=="vi")and co.vi or co.en;cb.BackgroundColor3=on and p.ac or p.cd;cb.TextColor3=on and Color3.fromRGB(10,14,22)or co.ac end)
end

act(pgs["6"],"respawn",function()local h=plr.Character and plr.Character:FindFirstChildOfClass("Humanoid");if h then h.Health=0 end end)
local tpB=mk("TextBox",{Size=UDim2.new(1,0,0,28),BackgroundColor3=p0.cd,Text="",PlaceholderText=L("tpPh"),TextColor3=p0.tx,PlaceholderColor3=Color3.fromRGB(150,160,180),Font=Enum.Font.Gotham,TextSize=11,ZIndex=43},pgs["6"]);cr(tpB,7)
act(pgs["6"],"tp",function()local q,mH=string.lower(tpB.Text or""),plr.Character and plr.Character:FindFirstChild("HumanoidRootPart");if q~=""and mH then for _,p in ipairs(P:GetPlayers())do if p~=plr and(string.find(string.lower(p.Name),q,1,true)or string.find(string.lower(p.DisplayName),q,1,true))then local tH=p.Character and p.Character:FindFirstChild("HumanoidRootPart");if tH then tp(mH,(tH.CFrame*CFrame.new(0,0,-3)).Position);break end end end end end)
act(pgs["6"],"lang",function()cfg.lang=(cfg.lang=="vi")and"en"or"vi";refUI()end);act(pgs["6"],"save",save)
act(pgs["6"],"clr",function()cfg={lang="vi",col="Cyan",wsOn=false,ws=16,avoid=false,ePlr=false,eEnt=false,bright=false,quest=false,cat=false,mail=false,cook=false,replay=false};appL();clrEsp();save();refUI()end)
act(pgs["6"],"del",function()cfg.bright=false;appL();clrEsp();gui:Destroy()end)
table.insert(refs,function(p)tpB.BackgroundColor3,tpB.PlaceholderText,tpB.TextColor3=p.cd,L("tpPh"),p.tx end)
local wDr=drag(mBtn,mBtn);drag(win,top)
hideB.MouseButton1Click:Connect(function()win.Visible=false end)
mBtn.MouseButton1Click:Connect(function()if not wDr()then win.Visible=not win.Visible end end)
openT("1");refUI()

local aE,aL=0,0
R.Heartbeat:Connect(function(dt)
	if not(gui and gui.Parent)then return end
	local hum=plr.Character and plr.Character:FindFirstChildOfClass("Humanoid");if hum and cfg.wsOn and hum.WalkSpeed~=cfg.ws then hum.WalkSpeed=cfg.ws end
	aE+=dt;if aE>=1 then aE=0;if cfg.ePlr or cfg.eEnt then refEsp()end end
	aL+=dt;if aL>=0.45 then aL=0
		local hrp=plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
		if hrp and not hrp.Anchored then
			if cfg.avoid then for _,o in ipairs(workspace:GetDescendants())do if(o:IsA("Model")or o:IsA("BasePart"))and not isPC(o)then local n=string.lower(o.Name);if string.find(n,"monster",1,true)or string.find(n,"quái",1,true)then local ad=adOf(o);if ad and(ad.Position-hrp.Position).Magnitude<=26 then for _,b in ipairs(workspace:GetDescendants())do if(b:IsA("Model")or b:IsA("BasePart"))and string.find(string.lower(b.Name),"bed",1,true)then local bad=adOf(b);if bad then tp(hrp,bad.Position+Vector3.new(0,2.5,0));break end end end;break end end end end end
			if cfg.cat then playC(hrp)end;if cfg.mail then fireN(W.mail,hrp)end;if cfg.cook then fireN(W.eat,hrp)end
			if cfg.quest then pcall(function()for _,d in ipairs(workspace:GetDescendants())do if d:IsA("PointLight")or d:IsA("SpotLight")or d:IsA("SurfaceLight")then d.Enabled=false elseif d:IsA("BasePart")and hasW(string.lower(d.Name.." "..pStr(d)),W.light)and d.Material==Enum.Material.Neon then d.Material=Enum.Material.SmoothPlastic end end end);if not fireN(W.mail,hrp)and not fireN(W.eat,hrp)and not fireN(W.poop,hrp)then playC(hrp)end end
		end
		if cfg.replay then for _,g in ipairs(pGui:GetDescendants())do if g:IsA("TextButton")and g.Visible then local t=string.lower(g.Text.." "..g.Name);if string.find(t,"replay",1,true)or string.find(t,"restart",1,true)or string.find(t,"chơi lại",1,true)then pcall(function()for _,c in ipairs(getconnections(g.MouseButton1Click))do c:Fire()end end)end end end end
	end
end)
