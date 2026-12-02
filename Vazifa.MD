sahifa yangilanganda birinchi defaut Telegram stars, premium, gifts, bulimlari chiqyapti keyin 1 soniyadan keyin banner, nft ijarasi, nomer olish, smm xizmatlar chqyapti buni tuzatda, To'lov usulini tanlang qismida yangi tulov tizimlarini qush 1-rasm Gram orqali , va 2-rasm Stars orqali avto degan hammmasi mukammmal sihlasin , 1 stars = 120 som , 1 gram = 15000 som, buni userlar bilmasin lekin user necha so'm da tuldirishini kiritadi va sen avtomatik gram yoki stars ga utkazib berasan choki qilib gram va stars orqali avtoni uzing ulashni bilsang kerak gram wallet: UQBcAwXk89fECFQpGmIiXX4Tnlz7UU-WwV9H3ASOwXIDD7oP , stars uchun token: 8961578739:AAF43rob26QhAIC2IM2CIdC8cO0J-UuDWzo , avto tulov uchun humo uzcard ucun docs: API Hujjatlar
API Base URL
https://pay.vednux.uz/api
Nusxa
v17
Versiya
4
Metod
UZS
Valyuta
POST
https://pay.vednux.uz/api/checkout/create
Yangi to'lov buyurtma yaratadi. pay_amount noyob summa qaytaradi.
{
  "shop_id": "SHOP_ID",
  "shop_key": "SHOP_KEY",
  "amount": 10000,
  "comment": "Izoh",
  "return_url": "https://saytingiz.uz/success",
  "ttl": 15
}Nusxa
GET / POST
https://pay.vednux.uz/api/checkout/check
Buyurtma holatini tekshiradi. status: pending, paid, cancel, expired.
{
  "shop_id": "SHOP_ID",
  "shop_key": "SHOP_KEY",
  "order": "AT..."
}Nusxa
POST
https://pay.vednux.uz/api/checkout/cancel
Kutilayotgan orderni bekor qiladi.
{
  "shop_id": "SHOP_ID",
  "shop_key": "SHOP_KEY",
  "order": "AT..."
}Nusxa
GET / POST
https://pay.vednux.uz/api/checkout/info
Kassa ma'lumotlari, balans va holat.
{
  "shop_id": "SHOP_ID",
  "shop_key": "SHOP_KEY"
}Nusxa
{
  "status": "success",
  "data": {
    "shopId": "85690895",
    "shopName": "Mening dokonim",
    "shopStatus": "confirm",
    "bankProvider": "humo",
    "cardLast4": "9622",
    "balance": 150000,
    "phoneStatus": "connected"
  }
} , shop:id : 84901641 , key: sk_44ea4f304283285a32eedfbc4321934f3308e4814422eabf , mukammmal qilib ulab test ham qiber
