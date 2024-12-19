# Sistema de stamina

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de stamina!**


### wortex_stamina

```lua

-- Apenas server-side

exports['wortex_stamina']:setStamina( player, value ) -- setar/remover stamina em um player. (value é um numero [boolean value])

-- Exemplo de uso:

addCommandHandler('stm', function (player, value)
    if not tonumber(value) or tonumber(value) < 0 then return end
    exports['wortex_stamina']:setStamina( player, not bell )
end)
```

