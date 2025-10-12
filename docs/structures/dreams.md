Fields of Dream objects/metatable, hooks are not shown.
```lua
DREAMS = {
	Name = "example", -- File name
	ID = 1, -- ID assigned at Dreams creation, same as ply:GetDreamID()
	DTVars = {}, -- Serverside list of all DTVars
	Phys = {[1] = DreamPhys{}...}, -- Collection of DreamPhys objects that will be considered in movement hooks
	-- DreamPhys objects are automatically setup by :AddRoom() but could be added manually
	
	Rooms = { -- Collection of DreamRoom objects by name
		["roomname"] = DreamRoom{},
		...
	}
	ListRooms = {[1] = DreamRoom{}}, -- Same as Rooms but index by DreamRoom.ID

	-- Variables used by default StartMove hook
	Gravity = 600,
	JumpPower = 400,
	MoveSpeed = 40,
	ShiftSpeed = 50,

	-- Tables used by DREAMS:AddNetReceiver(name, func), :AddNetSender(name, func) and :SendCommand(name, <ply &| data>)
	NetSenders = {["name"] = function()},
	NetReceivers = {["name"] = function()},
}
```