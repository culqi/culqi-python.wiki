El crear suscripciones te permite realizar cargos recurrentes a la tarjeta de un cliente. Una suscripción relaciona al objeto Customer y al objeto Plan que has creado previamente.

## Crear

```python
response = client.subscription.create({
      "card_id": card["data"]["id"],
      "plan_id": plan["data"]["id"],
})
print(response["data"])
```

## Leer

```python
response = client.subscription.read(subscription["data"]["id"])
print(response["data"])
```

## Actualizar

```python
metadatada = {
      "metadata": {
            "order_id": "0001"
      }
}
response = client.subscription.update(id_=subscription["data"]["id"], data=metadatada)
print(response["data"])
```

## Eliminar

```python
response = client.subscription.delete(id_=subscription["data"]["id"])
print(response["data"])
```

## Listar

```python
response = client.subscription.list()
assert "items" in response["data"]
```