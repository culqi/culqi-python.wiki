## Crear

```python 
response = culqi.customer.create({
      "address": "Avenida Lima 123213",
      "address_city": "LIMA",
      "country_code": "PE",
      "email": "richard@piedpiper.com",
      "first_name": "Richard",
      "last_name": "Piedpiper",
      "phone_number": "+51998989789",
})

print(response["data"])
```

## Leer

```python
response = culqi.customer.read(customer["data"]["id"])
print(response["data"])
```

## Actualizar

```python
metadatada = {
      "metadata": {
            "order_id": "0001"
      }
}
response = culqi.customer.update(id_=customer["data"]["id"], data=metadatada)
print(response["data"])
```

## Eliminar

```python
response = culqi.customer.delete(id_=customer["data"]["id"])
print(response["data"])
```

## Listar

```python
response = culqi.customer.list()
assert "items" in response["data"]
```
