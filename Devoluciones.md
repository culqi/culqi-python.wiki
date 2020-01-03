Una devolución te permite devolver un cargo que ha sido creado previamente y que aún no ha sido devuelto en su totalidad. Los fondos serán devueltos a la tarjeta de crédito o débito que se ha realizado el cargo.

## Crear

```python
response = culqi.refund.create({
      "amount": 100,
      "reason": "solicitud_comprador",
      "charge_id": charge["data"]["id"],
})

print(response["data"])
```

## Leer

```python
response = culqi.refund.read(refund["data"]["id"])
print(response["data"])
```

##### Actualizar

```python
metadatada = {
      "metadata": {
            "order_id": "0001"
      }
}
response = culqi.refund.update(id_=refund["data"]["id"], data=metadatada)
print(response["data"])
```

## Listar

```python
response = culqi.refund.list()
assert "items" in response["data"]
```