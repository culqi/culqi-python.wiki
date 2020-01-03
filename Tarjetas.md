## Crear

```python
card_data = {
      "token_id": token["data"]["id"],
      "customer_id": customer["data"]["id"],
}

card = client.card.create(data=card_data)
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
