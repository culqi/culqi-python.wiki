# Cargo

## Crear

```python

response = culqi.charge.create({
      "amount": 10000,
      "capture": False,
      "currency_code": "PEN",
      "description": "Venta de prueba",
      "email": "richard@piedpiper.com",
      "installments": 0,
      "source_id": token["data"]["id"],
})

print(response["data"])
```

## Capturar

```python
response = culqi.charge.capture(charge["data"]["id"])
print(response["data"])
```

## Leer

```python
response = culqi.charge.read(charge["data"]["id"])
print(response["data"])
```

## Actualizar

```python
metadatada = {
      "metadata": {
            "order_id": "0001"
      }
}
response = culqi.charge.update(id_=charge["data"]["id"], data=metadatada)
print(response["data"])
```

## Listar

```python
response = culqi.charge.list()
assert "items" in response["data"]
```