{
    "resourceType": "StructureDefinition",
    "id": "809679",
    "meta": {
        "versionId": "1",
        "lastUpdated": "2025-09-09T22:05:41.061+00:00",
        "source": "#SDA3e8xksLMK8MwM"
    },
    "url": "https://example.org/fhir/StructureDefinition/MedicationRequestHospital",
    "name": "MedicationRequestHospital",
    "status": "draft",
    "fhirVersion": "5.0.0",
    "kind": "resource",
    "abstract": false,
    "type": "MedicationRequest",
    "baseDefinition": "http://hl7.org/fhir/StructureDefinition/MedicationRequest",
    "derivation": "constraint",
    "differential": {
        "element": [
            {
                "id": "MedicationRequest",
                "path": "MedicationRequest",
                "definition": "Perfil para estandarizar prescripciones en el Hospital Regional."
            },
            {
                "id": "MedicationRequest.extension:nivelUrgenciaSandraP",
                "path": "MedicationRequest.extension",
                "sliceName": "nivelUrgenciaSandraP",
                "type": [
                    {
                        "code": "Extension",
                        "profile": [
                            "https://example.org/fhir/StructureDefinition/NivelUrgenciaSandraP"
                        ]
                    }
                ]
            },
            {
                "id": "MedicationRequest.medication.concept",
                "path": "MedicationRequest.medication.concept",
                "binding": {
                    "strength": "required",
                    "valueSet": "http://example.com/fhir/codesystem/medicamentos"
                }
            },
            {
                "id": "MedicationRequest.authoredOn",
                "path": "MedicationRequest.authoredOn",
                "min": 1
            },
            {
                "id": "MedicationRequest.requester",
                "path": "MedicationRequest.requester",
                "min": 1
            }
        ]
    }
}