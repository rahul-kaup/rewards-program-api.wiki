{
	"info": {
		"_postman_id": "74685ab0-ec9a-40b2-9c20-2cc71edd8c61",
		"name": "rewards-program",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "8615550",
		"_collection_link": "https://www.postman.com/rahul-kaup/workspace/rewards-program/collection/8615550-74685ab0-ec9a-40b2-9c20-2cc71edd8c61?action=share&source=collection_link&creator=8615550"
	},
	"item": [
		{
			"name": "/transactions - Save Transactions",
			"request": {
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "[\r\n    {\r\n        \"transactionId\" : \"1\",\r\n        \"customerId\" : \"1\",\r\n        \"transactionDate\": \"20230922\",\r\n        \"transactionAmount\": \"0\"\r\n    },\r\n    {\r\n        \"transactionId\" : \"2\",\r\n        \"customerId\" : \"1\",\r\n        \"transactionDate\": \"20230921\",\r\n        \"transactionAmount\": \"99.99\"\r\n    },\r\n    {\r\n        \"transactionId\" : \"3\",\r\n        \"customerId\" : \"2\",\r\n        \"transactionDate\": \"20230921\",\r\n        \"transactionAmount\": \"199.99\"\r\n    },\r\n    {\r\n        \"transactionId\" : \"4\",\r\n        \"customerId\" : \"3\",\r\n        \"transactionDate\": \"20220921\",\r\n        \"transactionAmount\": \"100\"\r\n    }\r\n\r\n]",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "http://localhost:8080/transactions",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"transactions"
					]
				}
			},
			"response": []
		},
		{
			"name": "/rewards - Update Rewards",
			"request": {
				"method": "POST",
				"header": [],
				"url": {
					"raw": "http://localhost:8080/rewards",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"rewards"
					]
				}
			},
			"response": []
		},
		{
			"name": "/rewards - Get Rewards",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://localhost:8080/rewards",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"rewards"
					]
				}
			},
			"response": []
		}
	]
}