**[tools]**

---

```json
[
  {
    "type": "function",
    "function": {
      "name": "get_listing_item",
      "description": "Retrieve detailed product listing information for a specific seller SKU from Amazon's Selling Partner API. Use this to get attributes, offers, fulfillment, and listing issues for a product in a specific marketplace. Required for accurate product management, inventory checks, and listing audits.",
      "parameters": {
        "type": "object",
        "properties": {
          "seller_id": {
            "type": "string",
            "description": "The Amazon seller's unique identifier (e.g., A1ABCDEF123456)"
          },
          "sku": {
            "type": "string",
            "description": "The product's Seller SKU (Stock Keeping Unit)"
          },
          "marketplace_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "minItems": 1,
            "description": "List of Amazon marketplace IDs (e.g., ATVPDKIKX0DER for US, A1PA6795UKMFR9 for DE, etc.)"
          },
          "included_data": {
            "type": "array",
            "items": {
              "type": "string",
              "enum": [
                "attributes",
                "issues",
                "offers",
                "fulfillmentAvailability",
                "procurement"
              ]
            },
            "description": "Optional. List of data sets to include in the response (e.g., attributes, offers, fulfillmentAvailability, issues, procurement)"
          },
          "issue_locale": {
            "type": "string",
            "description": "Optional. Locale for error messages and issues, e.g., 'en_US', 'de_DE'"
          }
        },
        "required": [
          "seller_id",
          "sku",
          "marketplace_ids"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "delete_listing_item",
      "description": "Delete a listing item from the seller catalog for specified marketplaces using Amazon Selling Partner API. This removes the listing for the SKU in the given marketplaces. Required for catalog cleanup and product removals.",
      "parameters": {
        "type": "object",
        "properties": {
          "seller_id": {
            "type": "string",
            "description": "The Amazon seller's unique identifier (e.g., A1ABCDEF123456)"
          },
          "sku": {
            "type": "string",
            "description": "The product SKU to delete from the catalog"
          },
          "marketplace_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "minItems": 1,
            "description": "List of Amazon marketplace IDs from which to delete the listing (e.g., ['ATVPDKIKX0DER'])"
          },
          "issue_locale": {
            "type": "string",
            "description": "Optional. Locale for error messages (e.g., 'en_US', 'de_DE')"
          }
        },
        "required": [
          "seller_id",
          "sku"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "search_listings_items",
      "description": "Search Amazon product listings for a specific seller using various filters. Retrieve summaries of multiple listings for catalog management, analytics, or reporting.",
      "parameters": {
        "type": "object",
        "properties": {
          "seller_id": {
            "type": "string",
            "description": "The Amazon seller's unique identifier (e.g., A1ABCDEF123456)"
          },
          "marketplace_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "minItems": 1,
            "description": "List of Amazon marketplace IDs to search within (e.g., ['ATVPDKIKX0DER'])"
          },
          "sku": {
            "type": "string",
            "description": "Optional. Filter by SKU or partial SKU match."
          },
          "product_type": {
            "type": "string",
            "description": "Optional. Filter results by product type (e.g., 'HEADPHONES')."
          },
          "keywords": {
            "type": "string",
            "description": "Optional. Search listings by keyword(s)."
          },
          "next_token": {
            "type": "string",
            "description": "Optional. Token for pagination to retrieve the next page of results."
          },
          "page_size": {
            "type": "integer",
            "minimum": 1,
            "maximum": 20,
            "description": "Optional. Number of results to return per page (maximum 20)."
          }
        },
        "required": [
          "seller_id",
          "marketplace_ids"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_orders",
      "description": "Retrieve a list of orders for one or more Amazon marketplaces with advanced filtering options. Supports filtering by date, order status, fulfillment channel, and more. Useful for order processing, analytics, and operational dashboards.",
      "parameters": {
        "type": "object",
        "properties": {
          "marketplace_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "minItems": 1,
            "description": "List of Amazon marketplace identifiers (e.g., ['ATVPDKIKX0DER'])"
          },
          "created_after": {
            "type": "string",
            "format": "date-time",
            "description": "Return orders created after this ISO 8601 date-time (UTC), e.g., '2023-01-01T00:00:00Z'"
          },
          "created_before": {
            "type": "string",
            "format": "date-time",
            "description": "Return orders created before this ISO 8601 date-time (UTC), e.g., '2023-01-31T23:59:59Z'"
          },
          "updated_after": {
            "type": "string",
            "format": "date-time",
            "description": "Return orders last updated after this ISO 8601 date-time (UTC)"
          },
          "updated_before": {
            "type": "string",
            "format": "date-time",
            "description": "Return orders last updated before this ISO 8601 date-time (UTC)"
          },
          "order_statuses": {
            "type": "array",
            "items": {
              "type": "string",
              "enum": [
                "Pending",
                "Unshipped",
                "PartiallyShipped",
                "Shipped",
                "Canceled",
                "Unfulfillable",
                "InvoiceUnconfirmed",
                "PendingAvailability"
              ]
            },
            "description": "Filter by order statuses (see Amazon documentation for all options)"
          },
          "fulfillment_channels": {
            "type": "array",
            "items": {
              "type": "string",
              "enum": [
                "MFN",
                "AFN"
              ]
            },
            "description": "Filter by fulfillment channels: MFN (Merchant Fulfilled Network), AFN (Amazon Fulfilled Network)"
          },
          "payment_methods": {
            "type": "array",
            "items": {
              "type": "string",
              "enum": [
                "COD",
                "CVS",
                "Other"
              ]
            },
            "description": "Filter by payment method (COD, CVS, Other)"
          },
          "buyer_email": {
            "type": "string",
            "description": "Filter orders by buyer email address"
          },
          "seller_order_id": {
            "type": "string",
            "description": "Filter orders by Seller Order ID"
          },
          "max_results_per_page": {
            "type": "integer",
            "minimum": 1,
            "maximum": 100,
            "description": "Maximum number of orders to return per page (default: 100, maximum: 100)"
          },
          "easy_ship_shipment_statuses": {
            "type": "array",
            "items": {
              "type": "string",
              "enum": [
                "PendingPickUp",
                "LabelCanceled",
                "PickedUp",
                "AtOriginFC",
                "AtDestinationFC",
                "Delivered",
                "RejectedByBuyer",
                "Undeliverable",
                "ReturnedToSeller",
                "ReturningToSeller"
              ]
            },
            "description": "Filter by Easy Ship shipment status (for IN Easy Ship enabled marketplaces)"
          },
          "next_token": {
            "type": "string",
            "description": "Token for pagination to retrieve the next page of results"
          }
        },
        "required": [
          "marketplace_ids"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_order_address",
      "description": "Retrieve the shipping address for a specific Amazon order using the order ID. Returns full recipient and delivery address details for fulfillment and customer service workflows.",
      "parameters": {
        "type": "object",
        "properties": {
          "order_id": {
            "type": "string",
            "description": "Amazon Order ID (e.g., '902-3159896-1390916')"
          }
        },
        "required": [
          "order_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_order_items",
      "description": "Retrieve all items within a specific Amazon order by order ID. Returns detailed product and quantity information for each item in the order, supporting fulfillment, analytics, and support workflows.",
      "parameters": {
        "type": "object",
        "properties": {
          "order_id": {
            "type": "string",
            "description": "Amazon Order ID (e.g., '902-3159896-1390916')"
          }
        },
        "required": [
          "order_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_order_items_buyer_info",
      "description": "Retrieve buyer information for each item in a specific Amazon order using the order ID. Returns buyer details at the item level to support customer service, invoicing, and order fulfillment workflows.",
      "parameters": {
        "type": "object",
        "properties": {
          "order_id": {
            "type": "string",
            "description": "Amazon Order ID (e.g., '902-3159896-1390916')"
          }
        },
        "required": [
          "order_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "update_shipment_status",
      "description": "Update the shipment status for a specific Amazon order. This is used for confirming Easy Ship shipment pickup or delivery, or for updating shipment details. Essential for shipping operations, compliance, and customer notifications.",
      "parameters": {
        "type": "object",
        "properties": {
          "order_id": {
            "type": "string",
            "description": "Amazon Order ID (e.g., '902-3159896-1390916')"
          },
          "marketplace_id": {
            "type": "string",
            "description": "Amazon Marketplace ID for the order (e.g., 'ATVPDKIKX0DER')"
          },
          "shipment_status": {
            "type": "string",
            "enum": [
              "ReadyForPickup",
              "PickedUp",
              "RefusedPickup"
            ],
            "description": "The shipment status to update: 'ReadyForPickup', 'PickedUp', or 'RefusedPickup'"
          }
        },
        "required": [
          "order_id",
          "marketplace_id",
          "shipment_status"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_order_regulated_info",
      "description": "Retrieve regulated information for a specific Amazon order, such as buyer consent or documents required for certain product categories. Useful for compliance and regulatory workflows.",
      "parameters": {
        "type": "object",
        "properties": {
          "order_id": {
            "type": "string",
            "description": "Amazon Order ID (e.g., '902-3159896-1390916')"
          }
        },
        "required": [
          "order_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "update_verification_status",
      "description": "Update the regulated information verification status for a specific Amazon order. Used for regulatory and compliance workflows when updating the verification state of documents or buyer responses. This endpoint stores verification status, reviewer information, and rejection reasons in the order record.",
      "parameters": {
        "type": "object",
        "properties": {
          "order_id": {
            "type": "string",
            "description": "Amazon Order ID (e.g., '902-3159896-1390916')"
          },
          "verification_data": {
            "type": "object",
            "description": "Object containing the verification status update with regulated_order_verification_status field. Expected fields include: status (Approved/Rejected/Pending), requires_merchant_action (boolean), rejection_reason (string), external_reviewer_id (string), and optional regulated_information (object).",
            "properties": {
              "regulated_order_verification_status": {
                "type": "object",
                "description": "Verification status details",
                "properties": {
                  "status": {
                    "type": "string",
                    "enum": [
                      "Approved",
                      "Rejected",
                      "Pending"
                    ],
                    "description": "Verification status"
                  },
                  "requires_merchant_action": {
                    "type": "boolean",
                    "description": "Whether merchant action is required"
                  },
                  "rejection_reason": {
                    "type": "string",
                    "description": "Reason for rejection if status is Rejected"
                  },
                  "external_reviewer_id": {
                    "type": "string",
                    "description": "ID of the external reviewer (defaults to MERCHANT)"
                  }
                }
              },
              "regulated_information": {
                "type": "object",
                "description": "Optional additional regulated information fields"
              }
            }
          }
        },
        "required": [
          "order_id",
          "verification_data"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "delete_inventory_item",
      "description": "Requests that Amazon deletes an item from the Sandbox Inventory in the sandbox environment. This is a sandbox\u2011only operation and must be directed to a sandbox endpoint. Refer to Selling Partner API sandbox for more information.",
      "parameters": {
        "type": "object",
        "properties": {
          "seller_sku": {
            "type": "string",
            "description": "A single seller SKU used for querying the specified seller SKU inventory summaries."
          },
          "marketplace_id": {
            "type": "string",
            "description": "The marketplace ID for the marketplace for which the sellerSku is to be deleted."
          }
        },
        "required": [
          "seller_sku",
          "marketplace_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_pricing",
      "description": "Returns pricing information for a seller's offer listings based on seller SKU or ASIN.",
      "parameters": {
        "type": "object",
        "properties": {
          "marketplace_id": {
            "type": "string",
            "description": "A marketplace identifier. Specifies the marketplace for which prices are returned."
          },
          "item_type": {
            "type": "string",
            "enum": [
              "Asin",
              "SellerSku"
            ],
            "description": "Indicates whether ASIN values or seller SKU values are used to identify items."
          },
          "asins": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "A list of up to twenty Amazon Standard Identification Number (ASIN) values used to identify items in the given marketplace."
          },
          "skus": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "A list of up to twenty seller SKU values used to identify items in the given marketplace."
          },
          "item_condition": {
            "type": "string",
            "enum": [
              "New",
              "Used",
              "Collectible",
              "Refurbished",
              "Club"
            ],
            "description": "Filters the offer listings based on item condition. Possible values: New, Used, Collectible, Refurbished, Club."
          },
          "offer_type": {
            "type": "string",
            "description": "Indicates whether to request pricing information for the seller's B2C or B2B offers. Default is B2C."
          }
        },
        "required": [
          "marketplace_id",
          "item_type"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_competitive_pricing",
      "description": "Returns competitive pricing information for a seller's offer listings based on seller SKU or ASIN.",
      "parameters": {
        "type": "object",
        "properties": {
          "marketplace_id": {
            "type": "string",
            "description": "A marketplace identifier. Specifies the marketplace for which prices are returned."
          },
          "item_type": {
            "type": "string",
            "enum": [
              "Asin",
              "SellerSku"
            ],
            "description": "Indicates whether ASIN values or seller SKU values are used to identify items. Possible values: Asin, Sku."
          },
          "asins": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "A list of up to twenty Amazon Standard Identification Number (ASIN) values used to identify items in the given marketplace."
          },
          "skus": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "A list of up to twenty seller SKU values used to identify items in the given marketplace."
          },
          "customer_type": {
            "type": "string",
            "enum": [
              "Consumer",
              "Business"
            ],
            "description": "Indicates whether to request pricing information from the point of view of Consumer or Business buyers. Default is Consumer."
          }
        },
        "required": [
          "marketplace_id",
          "item_type"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_listing_offers",
      "description": "Returns the lowest priced offers for a single SKU listing.",
      "parameters": {
        "type": "object",
        "properties": {
          "seller_sku": {
            "type": "string",
            "description": "Identifies an item in the given marketplace. SellerSKU is qualified by the seller's SellerId, which is included with every operation that you submit."
          },
          "marketplace_id": {
            "type": "string",
            "description": "A marketplace identifier. Specifies the marketplace for which prices are returned."
          },
          "item_condition": {
            "type": "string",
            "enum": [
              "New",
              "Used",
              "Collectible",
              "Refurbished",
              "Club"
            ],
            "description": "Filters the offer listings based on item condition. Possible values: New, Used, Collectible, Refurbished, Club."
          },
          "customer_type": {
            "type": "string",
            "enum": [
              "Consumer",
              "Business"
            ],
            "description": "Indicates whether to request Consumer or Business offers. Default is Consumer."
          }
        },
        "required": [
          "seller_sku",
          "marketplace_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_item_offers",
      "description": "Returns the lowest priced offers for a single item based on ASIN.",
      "parameters": {
        "type": "object",
        "properties": {
          "asin": {
            "type": "string",
            "description": "Identifies an item in the given marketplace."
          },
          "marketplace_id": {
            "type": "string",
            "description": "A marketplace identifier. Specifies the marketplace for which prices are returned."
          },
          "item_condition": {
            "type": "string",
            "enum": [
              "New",
              "Used",
              "Collectible",
              "Refurbished",
              "Club"
            ],
            "description": "Filters the offer listings based on item condition. Possible values: New, Used, Collectible, Refurbished, Club."
          },
          "customer_type": {
            "type": "string",
            "enum": [
              "Consumer",
              "Business"
            ],
            "description": "Indicates whether to request Consumer or Business offers. Default is Consumer."
          }
        },
        "required": [
          "asin",
          "marketplace_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_item_offers_batch",
      "description": "Returns the lowest priced offers for a batch of items based on ASIN.",
      "parameters": {
        "type": "object",
        "properties": {
          "requests": {
            "type": "array",
            "description": "A list of getListingOffers batched requests to run.",
            "items": {
              "type": "object",
              "properties": {
                "marketplace_id": {
                  "type": "string",
                  "description": "A marketplace identifier. Specifies the marketplace for which prices are returned."
                },
                "item_condition": {
                  "type": "string",
                  "enum": [
                    "New",
                    "Used",
                    "Collectible",
                    "Refurbished",
                    "Club"
                  ],
                  "description": "Filters the offer listings based on item condition. Possible values: New, Used, Collectible, Refurbished, Club."
                },
                "customer_type": {
                  "type": "string",
                  "enum": [
                    "Consumer",
                    "Business"
                  ],
                  "description": "Indicates whether to request Consumer or Business offers. Default is Consumer."
                }
              }
            }
          }
        },
        "required": [
          "requests"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_listing_offers_batch",
      "description": "Returns the lowest priced offers for a batch of listings by SKU.",
      "parameters": {
        "type": "object",
        "properties": {
          "requests": {
            "type": "array",
            "description": "A list of getListingOffers batched requests to run.",
            "items": {
              "type": "object",
              "properties": {
                "marketplace_id": {
                  "type": "string",
                  "description": "A marketplace identifier. Specifies the marketplace for which prices are returned."
                },
                "item_condition": {
                  "type": "string",
                  "enum": [
                    "New",
                    "Used",
                    "Collectible",
                    "Refurbished",
                    "Club"
                  ],
                  "description": "Filters the offer listings based on item condition. Possible values: New, Used, Collectible, Refurbished, Club."
                },
                "customer_type": {
                  "type": "string",
                  "enum": [
                    "Consumer",
                    "Business"
                  ],
                  "description": "Indicates whether to request Consumer or Business offers. Default is Consumer."
                }
              }
            }
          }
        },
        "required": [
          "requests"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_featured_offer_expected_price_batch",
      "description": "Returns the set of responses that correspond to the batched list of up to 40 requests defined in the request body. The response for each successful (HTTP status code 200) request in the set includes the computed listing price at or below which a seller can expect to become the featured offer (before applicable promotions). This is called the featured offer expected price (FOEP). Featured offer is not guaranteed because competing offers might change. Other offers might be featured based on factors such as fulfillment capabilities to a specific customer. The response to an unsuccessful request includes the available error text.",
      "parameters": {
        "type": "object",
        "properties": {
          "requests": {
            "type": "array",
            "description": "A batched list of FOEP requests.",
            "items": {
              "type": "object",
              "properties": {
                "sku": {
                  "type": "string",
                  "description": "The seller SKU of the item."
                },
                "marketplace_id": {
                  "type": "string",
                  "description": "The marketplace ID is the globally unique identifier of a marketplace."
                },
                "segment": {
                  "type": "object",
                  "description": "Input segment for featured offer expected price. The segment contains the location information for which featured offer expected price is requested."
                }
              }
            }
          }
        },
        "required": [
          "requests"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "search_catalog_items",
      "description": "Search for a list of Amazon catalog items and item-related information. You can search by identifier or by keywords.",
      "parameters": {
        "type": "object",
        "properties": {
          "marketplace_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "List of Amazon marketplace identifiers (length \u2264 1). Required for all requests."
          },
          "keywords": {
            "type": "string",
            "description": "Keywords to search for. Cannot be used with identifiers."
          },
          "brand_names": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Comma-delimited list of brand names to limit keyword searches. Cannot be used with identifiers."
          },
          "classification_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Comma-delimited list of classification IDs to limit keyword searches. Cannot be used with identifiers."
          },
          "page_size": {
            "type": "integer",
            "description": "Number of results per page (\u2264 20, defaults to 10)."
          },
          "page_token": {
            "type": "string",
            "description": "Token to fetch a specific results page."
          }
        },
        "required": [
          "marketplace_ids"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "create_report",
      "description": "Creates a report in the Selling Partner API Reports 2021-06-30 version.",
      "parameters": {
        "type": "object",
        "properties": {
          "report_type": {
            "type": "string",
            "description": "The report type to create. Refer to SP\u2011API Report Type Values."
          },
          "marketplace_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "List of Amazon marketplace identifiers (length 1\u201125). The report will contain data for all specified marketplaces."
          },
          "data_start_time": {
            "type": "string",
            "format": "date-time",
            "description": "Start of the date-time range for the report data in ISO 8601 format. Defaults to now if not provided."
          },
          "data_end_time": {
            "type": "string",
            "format": "date-time",
            "description": "End of the date-time range for the report data in ISO 8601 format. Defaults to now if not provided."
          },
          "report_options": {
            "type": "object",
            "description": "Optional: Additional key-value pairs to customize the report generation, varies by report type."
          }
        },
        "required": [
          "report_type",
          "marketplace_ids"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_reports",
      "description": "Returns details for reports matching the specified filters in the Selling Partner API Reports 2021-06-30 version.",
      "parameters": {
        "type": "object",
        "properties": {
          "report_types": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "A list of report types (length 1-10) to filter reports. Either report_types or next_token is required."
          },
          "processing_statuses": {
            "type": "array",
            "items": {
              "type": "string",
              "enum": [
                "CANCELLED",
                "DONE",
                "FATAL",
                "IN_PROGRESS",
                "IN_QUEUE"
              ]
            },
            "description": "Filter reports by processing status. Valid values: CANCELLED, DONE, FATAL, IN_PROGRESS, IN_QUEUE."
          },
          "marketplace_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "A list of marketplace IDs (length 1-10) to filter reports. Returned reports match at least one of these marketplaces."
          },
          "page_size": {
            "type": "integer",
            "description": "Maximum number of reports to return per page (1-100, default 10)."
          },
          "created_since": {
            "type": "string",
            "format": "date-time",
            "description": "Earliest report creation date-time in ISO 8601 format. Defaults to 90 days ago."
          },
          "created_until": {
            "type": "string",
            "format": "date-time",
            "description": "Latest report creation date-time in ISO 8601 format. Defaults to now."
          },
          "next_token": {
            "type": "string",
            "description": "Use to request the next page of results. If provided, it must be the only parameter."
          }
        },
        "required": []
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "cancel_report",
      "description": "Cancels the specified report. Only reports with processingStatus=IN_QUEUE can be cancelled. Cancelled reports are returned in subsequent calls to getReport and getReports.",
      "parameters": {
        "type": "object",
        "properties": {
          "report_id": {
            "type": "string",
            "description": "The identifier for the report to cancel. This ID is unique only in combination with the seller ID."
          }
        },
        "required": [
          "report_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_report_document",
      "description": "Returns the information required to retrieve the contents of a report document.",
      "parameters": {
        "type": "object",
        "properties": {
          "report_document_id": {
            "type": "string",
            "description": "The identifier for the report document. This ID is required to fetch the report contents."
          }
        },
        "required": [
          "report_document_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_report_schedules",
      "description": "Returns report schedule details that match the filters specified.",
      "parameters": {
        "type": "object",
        "properties": {
          "report_types": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "A list of report types used to filter report schedules. Length between 1 and 10."
          }
        },
        "required": []
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "create_report_schedule",
      "description": "Creates a new report schedule. If a report schedule with the same report type and marketplace IDs already exists, it will be cancelled and replaced with this one.",
      "parameters": {
        "type": "object",
        "properties": {
          "report_type": {
            "type": "string",
            "description": "The report type. Refer to Report Type Values for valid options."
          },
          "marketplace_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "A list of marketplace identifiers for the report schedule. Length between 1 and 25."
          },
          "period": {
            "type": "string",
            "description": "One of the predefined ISO 8601 periods that specifies how often a report should be created (e.g., PT5M, PT1H, P1D, P1M)."
          },
          "report_options": {
            "type": "object",
            "description": "Additional information passed to reports. This varies by report type."
          }
        },
        "required": [
          "report_type",
          "marketplace_ids",
          "period"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_report_schedule",
      "description": "Returns report schedule details for the report schedule that you specify.",
      "parameters": {
        "type": "object",
        "properties": {
          "report_schedule_id": {
            "type": "string",
            "description": "The identifier for the report schedule. This identifier is unique only in combination with a seller ID."
          }
        },
        "required": [
          "report_schedule_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "cancel_report_schedule",
      "description": "Cancels the report schedule that you specify.",
      "parameters": {
        "type": "object",
        "properties": {
          "report_schedule_id": {
            "type": "string",
            "description": "The identifier for the report schedule. This identifier is unique only in combination with a seller ID."
          }
        },
        "required": [
          "report_schedule_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "create_feed_document",
      "description": "Creates a feed document for the feed type you specify. This operation returns a presigned URL for uploading the feed content, as well as a feedDocumentId to be used in a subsequent createFeed request.",
      "parameters": {
        "type": "object",
        "properties": {
          "content_type": {
            "type": "string",
            "description": "The content type of the feed document to upload (for example, 'text/xml; charset=UTF-8')."
          }
        },
        "required": [
          "content_type"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "create_feed",
      "description": "Creates a feed. Upload the contents of the feed document before calling this operation. Returns a feed identifier for tracking feed processing status.",
      "parameters": {
        "type": "object",
        "properties": {
          "feed_type": {
            "type": "string",
            "description": "The feed type. Determines the processing logic and schema required for the feed. Example: 'POST_PRODUCT_DATA'."
          },
          "marketplace_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "A list of marketplace identifiers where the feed will be applied. Required length between 1 and 25."
          },
          "input_feed_document_id": {
            "type": "string",
            "description": "The document identifier returned by the createFeedDocument operation. You must upload the feed document contents before calling createFeed."
          },
          "feed_options": {
            "type": "object",
            "description": "Optional parameters to control feed processing. These vary depending on the feed type."
          }
        },
        "required": [
          "feed_type",
          "marketplace_ids",
          "input_feed_document_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_feed",
      "description": "Returns feed details for the feed you specify, including processing status and the resultDocumentId if available. Use this to check the status of a feed submission or retrieve the document ID for downloading results.",
      "parameters": {
        "type": "object",
        "properties": {
          "feed_id": {
            "type": "string",
            "description": "The unique identifier for the feed. This ID is unique only in combination with the seller ID."
          }
        },
        "required": [
          "feed_id"
        ]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "get_feed_document",
      "description": "Returns the information required to retrieve the contents of the specified feed document. This includes a presigned URL for downloading the feed document and its compression details, if applicable.",
      "parameters": {
        "type": "object",
        "properties": {
          "feed_document_id": {
            "type": "string",
            "description": "The identifier of the feed document to retrieve."
          }
        },
        "required": [
          "feed_document_id"
        ]
      }
    }
  }
]
```