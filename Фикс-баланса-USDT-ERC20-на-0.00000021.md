Все остатки балансов пользователей выходящие за пределы 6 знаков после запятой переводим на баланс нашего бота:

```
bot_member =  Member.find_by_email('bot-market+bargainer@bitzlato.com')  

Account.where(currency_id: 'usdt-erc20').select { |a| a.amount.to_s.split('.').second.length > 6 }.map do |a|
  amount = a.amount.to_s.gsub(/^[0-9]+\.[0-9]{6}/,'0.000000').to_d
  InternalTransfer.create!(currency: a.currency, sender_id: a.member_id, receiver: bot_member, amount: amount); puts amount.to_s
end
```

Делаем псевдо-депозит на 0.00000021 на баланс бота: