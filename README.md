import asyncio
import os
import uuid
import time
from telethon import TelegramClient
from telethon.tl.functions.channels import (
    CreateChannelRequest,
    InviteToChannelRequest,
    EditAdminRequest,
    LeaveChannelRequest
)
from telethon.tl.functions.channels import EditCreatorRequest
from telethon.tl import functions
from telethon.tl.types import ChatAdminRights
from telethon.errors import UserAlreadyParticipantError, ChatNotModifiedError

# ================== DEMO ==================
print("🚀 Telegram Auto Tool ishga tushdi")
print("Eminov Kamron | @Mr_Eminovv")
print("Qurilma ID:", str(uuid.uuid4()))
print("=================================\n")

# ================== SOZLAMALAR ==================
API_ID = 29613964
API_HASH = "c7a5077767ec519bb258b885bd1a4d2a"
BOT_USERNAME = "tinglabot"
SESSIONS_DIR = "sessions"
LIMIT_PER_DAY = 50          # 1 akkountda kunlik maksimal guruh soni
ACCOUNT_LOG_FILE = "account_log.txt"

if not os.path.exists(SESSIONS_DIR):
    os.makedirs(SESSIONS_DIR)

# ================== YORDAMCHI ==================
def clear():
    os.system("clear")

def get_sessions():
    return [f.replace(".session", "") for f in os.listdir(SESSIONS_DIR) if f.endswith(".session")]

def select_sessions_manual():
    sessions = get_sessions()
    if not sessions:
        return []

    print("\nMavjud akkauntlar:")
    for i, s in enumerate(sessions, 1):
        print(f"{i}) {s}")

    choice = input("\nTanlang (1 | 1,3,5 | 1-10 | all): ").strip()

    if choice.lower() == "all":
        return sessions

    selected = set()
    for part in choice.split(","):
        part = part.strip()
        if "-" in part:
            a, b = part.split("-")
            if a.isdigit() and b.isdigit():
                for i in range(int(a), int(b) + 1):
                    if 1 <= i <= len(sessions):
                        selected.add(sessions[i - 1])
        elif part.isdigit():
            i = int(part)
            if 1 <= i <= len(sessions):
                selected.add(sessions[i - 1])

    return list(selected)

# ================== ACCOUNT LOG ==================
def read_account_log():
    log = {}
    if os.path.exists(ACCOUNT_LOG_FILE):
        with open(ACCOUNT_LOG_FILE, "r") as f:
            for line in f:
                acc, ts = line.strip().split("|")
                log[acc] = float(ts)
    return log

def update_account_log(account):
    log = read_account_log()
    log[account] = time.time()
    with open(ACCOUNT_LOG_FILE, "w") as f:
        for acc, ts in log.items():
            f.write(f"{acc}|{ts}\n")

def can_use_account(account):
    log = read_account_log()
    if account not in log:
        return True
    last_time = log[account]
    if time.time() - last_time >= 86400:  # 24 soat
        return True
    return False

# ================== GURUH YARATISH TEZ ==================
async def create_group(client, i):
    group_name = f"Guruh {i}"
    try:
        result = await client(CreateChannelRequest(
            title=group_name,
            about="Guruh sizniki ✅",
            megagroup=True
        ))
    except Exception as e:
        print(f"❌ {group_name} ochilmadi: {e}")
        return None

    ch = result.chats[0]

    try:
        await client(functions.channels.TogglePreHistoryHiddenRequest(ch, False))
    except ChatNotModifiedError:
        pass

    try:
        bot = await client.get_entity(BOT_USERNAME)
        await client(InviteToChannelRequest(ch, [bot]))
    except UserAlreadyParticipantError:
        pass

    await client.send_message(ch, f"{group_name} tayyor ✅")
    print(f"✅ {group_name} ochildi")
    await asyncio.sleep(0.1)  # super fast minimal kutish
    return group_name

async def create_groups():
    clear()
    sessions = select_sessions_manual()
    if not sessions:
        input("Akkaunt tanlanmadi. Enter...")
        return

    count = int(input("Nechta guruh?: "))

    for sess in sessions:
        if not can_use_account(sess):
            print(f"⏳ {sess} - 24 soat ichida maksimal guruh ochgan. O‘tkazildi.")
            continueclient = TelegramClient(os.path.join(SESSIONS_DIR, sess), API_ID, API_HASH)
        await client.start()
        print(f"\n🚀 {sess} akkaunt ishlayapti...")

        groups_created = 0
        for i in range(1, count + 1):
            if groups_created >= LIMIT_PER_DAY:
                print(f"⚠️ {sess} - kunlik limitga yetildi.")
                break
            result = await create_group(client, i)
            if result:
                groups_created += 1

        await client.disconnect()
        update_account_log(sess)
        print(f"✅ {sess} akkaunt tugadi, {groups_created} guruh yaratildi.\n")

    input("BARCHASI TUGADI. Enter...")

# ================== QOLGAN FUNKSIYALAR ==================
async def add_account():
    clear()
    phone = input("Telefon raqam (+998...): ")
    name = phone.replace("+", "").replace(" ", "")
    client = TelegramClient(os.path.join(SESSIONS_DIR, name), API_ID, API_HASH)
    await client.start(phone=phone)
    await client.disconnect()
    input("Akkaunt qo‘shildi. Enter...")

def delete_account():
    clear()
    sessions = get_sessions()
    for i, s in enumerate(sessions, 1):
        print(f"{i}) {s}")
    c = input("Qaysini o‘chirasiz?: ")
    if c.isdigit():
        os.remove(os.path.join(SESSIONS_DIR, sessions[int(c)-1] + ".session"))
    input("Enter...")

async def add_user_to_groups():
    clear()
    sessions = select_sessions_manual()
    username = input("Qo‘shiladigan user (@username): ")
    for sess in sessions:
        client = TelegramClient(os.path.join(SESSIONS_DIR, sess), API_ID, API_HASH)
        await client.start()
        for d in await client.get_dialogs():
            if d.is_group:
                try:
                    await client(InviteToChannelRequest(d.entity, [username]))
                except:
                    pass
        await client.disconnect()
    input("Tugadi. Enter...")

async def send_message_to_groups():
    clear()
    sessions = select_sessions_manual()
    message = input("Xabar matni: ")
    for sess in sessions:
        client = TelegramClient(os.path.join(SESSIONS_DIR, sess), API_ID, API_HASH)
        await client.start()
        for d in await client.get_dialogs():
            if d.is_group:
                try:
                    await client.send_message(d.entity, message)
                except:
                    pass
        await client.disconnect()
    input("Tugadi. Enter...")

async def give_admin():
    clear()
    sessions = select_sessions_manual()
    username = input("Admin bo‘ladigan user: ")
    rights = ChatAdminRights(
        change_info=True,
        post_messages=True,
        edit_messages=True,
        delete_messages=True,
        ban_users=True,
        invite_users=True,
        pin_messages=True,
        add_admins=False
    )
    for sess in sessions:
        client = TelegramClient(os.path.join(SESSIONS_DIR, sess), API_ID, API_HASH)
        await client.start()
        for d in await client.get_dialogs():
            if d.is_group:
                try:
                    await client(EditAdminRequest(d.entity, username, rights, "Admin"))
                except:
                    pass
        await client.disconnect()
    input("Tugadi. Enter...")

async def give_owner():
    clear()
    sessions = select_sessions_manual()
    username = input("Ega bo‘ladigan user (@username): ")
    for sess in sessions:
        client = TelegramClient(os.path.join(SESSIONS_DIR, sess), API_ID, API_HASH)
        await client.start()
        for d in await client.get_dialogs():
            if d.is_group:
                try:
                    await client(EditCreatorRequest(d.entity, username))
                    print(f"✅ {username} ga egalik berildi: {d.name}")
                except:
                    print(f"❌ {d.name} da egalik berilmadi")
        await client.disconnect()
    input("Tugadi. Enter...")async def leave_all_groups():
    clear()
    sessions = select_sessions_manual()
    for sess in sessions:
        client = TelegramClient(os.path.join(SESSIONS_DIR, sess), API_ID, API_HASH)
        await client.start()
        for d in await client.get_dialogs():
            if d.is_group:
                try:
                    await client(LeaveChannelRequest(d.entity))
                    print(f"✅ {d.name} dan chiqildi")
                except:
                    pass
        await client.disconnect()
    input("Tugadi. Enter...")

async def count_groups():
    clear()
    sessions = select_sessions_manual()
    for sess in sessions:
        client = TelegramClient(os.path.join(SESSIONS_DIR, sess), API_ID, API_HASH)
        await client.start()
        groups = [d for d in await client.get_dialogs() if d.is_group]
        print(f"📌 {sess} da guruhlar soni: {len(groups)}")
        await client.disconnect()
    input("Enter...")

# ================== MENYU ==================
def menu():
    clear()
    print("1. Akkaunt qo‘shish")
    print("2. Akkauntlar ro‘yxati")
    print("3. Guruh yaratish (Very Fast)")
    print("4. Akkaunt o‘chirish")
    print("5. Guruhga user qo‘shish")
    print("6. Guruhlarga xabar yuborish")
    print("7. Userga admin berish")
    print("8. Userga egalik berish")
    print("9. Barcha guruh va kanallardan chiqish")
    print("10. Akkuntdagi guruhlar sonini tekshirish")
    print("0. Chiqish")

# ================== ASOSIY ==================
async def main():
    while True:
        menu()
        c = input("Tanlang: ")
        if c == "1":
            await add_account()
        elif c == "2":
            clear()
            for s in get_sessions():
                print("-", s)
            input("Enter...")
        elif c == "3":
            await create_groups()
        elif c == "4":
            delete_account()
        elif c == "5":
            await add_user_to_groups()
        elif c == "6":
            await send_message_to_groups()
        elif c == "7":
            await give_admin()
        elif c == "8":
            await give_owner()
        elif c == "9":
            await leave_all_groups()
        elif c == "10":
            await count_groups()
        elif c == "0":
            break

if __name__ == "__main__":
    asyncio.run(main())
