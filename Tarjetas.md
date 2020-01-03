El objeto Tarjeta se usa para crear cargos posteriores a una tarjeta. Recuerda que un Token por si solo vence a los 5 minutos de creado, pero si lo conviertes en una Tarjeta podrás realizar cargos posteriores. Podrás relacionar múltiples tarjeta al mismo Cliente.

## Crear

```python
card = client.card.create({
      "token_id": "CARD_TOKEN",
      "customer_id": "CUSTOMER_ID",
})
print(card["data"])
```

## Leer

```python
retrieved_card = client.card.read(card["data"]["id"])
print(retrieved_card["data"])
```

## Actualizar

```python
metadatada = {
      "metadata": {
            "order_id": "0001"
      }
}
updated_card = client.card.update(id_=card["data"]["id"], data=metadatada)
print(updated_card["data"])
```

## Eliminar

```python
deleted_card = client.card.delete(id_=card["data"]["id"])
print(deleted_card["data"])
```

## Listar

```python
retrieved_card_list = client.card.list()
assert "items" in retrieved_card_list["data"]
```
