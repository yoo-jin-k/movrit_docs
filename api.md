# API 색인

서버 컨트롤러에서 찾은 HTTP 매핑 선언 304개를 첫 경로별로 묶었습니다. 기본 경로와 메서드 경로를 정적으로 조합한 목록입니다. 실행 가능 여부와 요청 필드는 담당 컨트롤러와 요청 객체에서 확인하세요.

## admin (56개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/admin/campaigns/{campaignId}/eligibility-requirement` | AdminCampaignController |
| DELETE | `/api/admin/notices/{id}` | NoticeController |
| GET | `/api/admin/audit-logs` | AuditLogController |
| GET | `/api/admin/campaign-applications` | AdminCampaignApplicationController |
| GET | `/api/admin/campaign-contents` | AdminCampaignContentController |
| GET | `/api/admin/campaigns/{campaignId}/eligibility-requirement` | AdminCampaignController |
| GET | `/api/admin/campaigns` | AdminCampaignController |
| GET | `/api/admin/cancel-requests` | ParticipationChangeController |
| GET | `/api/admin/channel-verifications/{connectionId}/evidence` | AdminChannelVerificationController |
| GET | `/api/admin/channel-verifications` | AdminChannelVerificationController |
| GET | `/api/admin/collaborations` | AdminConsoleController |
| GET | `/api/admin/community/posts/{postId}` | CommunityAdminController |
| GET | `/api/admin/community/posts` | CommunityAdminController |
| GET | `/api/admin/content-reports` | ReportController |
| GET | `/api/admin/creators/{creatorId}` | AdminConsoleController |
| GET | `/api/admin/creators` | AdminConsoleController |
| GET | `/api/admin/dashboard` | AdminDashboardController |
| GET | `/api/admin/extension-requests` | ParticipationChangeController |
| GET | `/api/admin/members/{memberId}/extensions` | ParticipationChangeController |
| GET | `/api/admin/members/{memberId}` | AdminConsoleController |
| GET | `/api/admin/members` | AdminConsoleController |
| GET | `/api/admin/notices` | NoticeController |
| GET | `/api/admin/orders/{orderId}` | AdminConsoleController |
| GET | `/api/admin/orders` | AdminConsoleController |
| GET | `/api/admin/penalties` | ParticipationController |
| GET | `/api/admin/preorders/{preorderId}` | AdminConsoleController |
| GET | `/api/admin/preorders` | AdminConsoleController |
| GET | `/api/admin/reports/export` | AdminConsoleController |
| GET | `/api/admin/reports` | AdminConsoleController |
| GET | `/api/admin/sellers/pending` | AdminSellerController |
| GET | `/api/admin/sellers/{sellerId}` | AdminConsoleController |
| GET | `/api/admin/sellers` | AdminSellerController |
| GET | `/api/admin/settings` | AdminConsoleController |
| GET | `/api/admin/unselected-campaigns` | ParticipationChangeController |
| GET | `/api/admin/visit-analytics` | AdminVisitAnalyticsController |
| PATCH | `/api/admin/campaign-applications/{applicationId}/manage` | AdminCampaignApplicationController |
| PATCH | `/api/admin/campaign-applications/{applicationId}/reject` | AdminCampaignApplicationController |
| PATCH | `/api/admin/campaign-applications/{applicationId}/select` | AdminCampaignApplicationController |
| PATCH | `/api/admin/campaign-contents/{submissionId}/approve` | AdminCampaignContentController |
| PATCH | `/api/admin/campaign-contents/{submissionId}/request-revision` | AdminCampaignContentController |
| PATCH | `/api/admin/campaigns/{campaignId}/close` | AdminCampaignController |
| PATCH | `/api/admin/campaigns/{campaignId}/reopen` | AdminCampaignController |
| PATCH | `/api/admin/cancel-requests/{requestId}` | ParticipationChangeController |
| PATCH | `/api/admin/channel-verifications/{connectionId}/approve` | AdminChannelVerificationController |
| PATCH | `/api/admin/channel-verifications/{connectionId}/reject` | AdminChannelVerificationController |
| PATCH | `/api/admin/community/comments/{commentId}/visibility` | CommunityAdminController |
| PATCH | `/api/admin/community/posts/{postId}/visibility` | CommunityAdminController |
| PATCH | `/api/admin/content-reports/{reportId}` | ReportController |
| PATCH | `/api/admin/penalties/{penaltyId}/revoke` | ParticipationController |
| PATCH | `/api/admin/sellers/{sellerId}/approve` | AdminSellerController |
| PATCH | `/api/admin/sellers/{sellerId}/reject` | AdminSellerController |
| POST | `/api/admin/deadline-reminders/run` | ParticipationController |
| POST | `/api/admin/notices` | NoticeController |
| POST | `/api/admin/participation-jobs/run` | ParticipationChangeController |
| PUT | `/api/admin/campaigns/{campaignId}/eligibility-requirement` | AdminCampaignController |
| PUT | `/api/admin/notices/{id}` | NoticeController |

## auth (14개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/auth/google/callback` | AuthController |
| GET | `/api/auth/google/login-url` | AuthController |
| GET | `/api/auth/kakao/callback` | AuthController |
| GET | `/api/auth/kakao` | AuthController |
| GET | `/api/auth/me` | AuthController |
| GET | `/api/auth/password/reset/validate` | PasswordResetController |
| GET | `/api/auth/social/accounts` | AuthController |
| GET | `/api/auth/social/google/link-url` | AuthController |
| GET | `/api/auth/social/kakao/link-url` | AuthController |
| POST | `/api/auth/login` | AuthController |
| POST | `/api/auth/logout` | AuthController |
| POST | `/api/auth/password/forgot` | PasswordResetController |
| POST | `/api/auth/password/reset` | PasswordResetController |
| POST | `/api/auth/refresh` | AuthController |

## brands (7개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/brands/{brandId}` | BrandController |
| GET | `/api/brands/mine` | BrandController |
| PATCH | `/api/brands/{brandId}/status` | BrandController |
| POST | `/api/brands/{brandId}/cover` | BrandController |
| POST | `/api/brands/{brandId}/logo` | BrandController |
| POST | `/api/brands` | BrandController |
| PUT | `/api/brands/{brandId}` | BrandController |

## campaign-applications (1개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/campaign-applications/{applicationId}/visit-snapshot` | CampaignVisitEvidenceController |

## campaign-contents (9개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/campaign-contents/mine` | CampaignContentController |
| GET | `/api/campaign-contents/seller` | CampaignContentController |
| GET | `/api/campaign-contents/{submissionId}/metrics` | ContentMetricController |
| PATCH | `/api/campaign-contents/{submissionId}/approve` | CampaignContentController |
| PATCH | `/api/campaign-contents/{submissionId}/request-revision` | CampaignContentController |
| POST | `/api/campaign-contents/ai/applications/{applicationId}/precheck` | ContentPrecheckController |
| POST | `/api/campaign-contents/applications/{applicationId}/links` | CampaignContentController |
| POST | `/api/campaign-contents/applications/{applicationId}` | CampaignContentController |
| PUT | `/api/campaign-contents/{submissionId}/metrics` | ContentMetricController |

## campaign-image-assets (3개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/campaign-image-assets/{assetId}/content` | CampaignMediaController |
| GET | `/api/campaign-image-assets/{assetId}/preview` | CampaignMediaController |
| POST | `/api/campaign-image-assets` | CampaignMediaController |

## campaigns (60개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/campaigns/{campaignId}/eligibility-requirement` | CampaignEligibilityRequirementController |
| DELETE | `/api/campaigns/{campaignId}/presentation/detail-image` | CampaignPresentationController |
| DELETE | `/api/campaigns/{campaignId}/presentation/representative-image` | CampaignPresentationController |
| GET | `/api/campaigns/applications/mine/workspaces` | CampaignApplicationController |
| GET | `/api/campaigns/applications/mine` | CampaignApplicationController |
| GET | `/api/campaigns/applications/seller` | CampaignApplicationController |
| GET | `/api/campaigns/applications/{applicationId}/changes` | ParticipationChangeController |
| GET | `/api/campaigns/applications/{applicationId}/extensions` | ParticipationChangeController |
| GET | `/api/campaigns/applications/{applicationId}/participant-activity` | ParticipationController |
| GET | `/api/campaigns/applications/{applicationId}/purchase-proof/evidence` | PurchaseReviewController |
| GET | `/api/campaigns/applications/{applicationId}/purchase-proof` | PurchaseReviewController |
| GET | `/api/campaigns/applications/{applicationId}/seller-detail` | CampaignApplicationController |
| GET | `/api/campaigns/applications/{applicationId}/shipment` | CampaignShippingController |
| GET | `/api/campaigns/applications/{applicationId}/visit-reservation` | ParticipationController |
| GET | `/api/campaigns/extension-requests` | ParticipationChangeController |
| GET | `/api/campaigns/purchase-paybacks` | PurchaseReviewController |
| GET | `/api/campaigns/shipping/couriers` | CampaignShippingController |
| GET | `/api/campaigns/{campaignId}/application-form` | CampaignApplicationController |
| GET | `/api/campaigns/{campaignId}/content-performance` | ContentMetricController |
| GET | `/api/campaigns/{campaignId}/eligibility-requirement` | CampaignEligibilityRequirementController |
| GET | `/api/campaigns/{campaignId}/eligibility` | CampaignApplicationController |
| GET | `/api/campaigns/{campaignId}/presentation/manage` | CampaignMediaController |
| GET | `/api/campaigns/{campaignId}/presentation/public` | CampaignMediaController |
| GET | `/api/campaigns/{campaignId}/presentation` | CampaignPresentationController |
| GET | `/api/campaigns/{campaignId}/shipping/export` | CampaignShippingController |
| GET | `/api/campaigns/{campaignId}/shipping` | CampaignShippingController |
| GET | `/api/campaigns/{campaignId}/visit-history` | CampaignVisitEvidenceController |
| PATCH | `/api/campaigns/applications/bulk` | CampaignApplicationController |
| PATCH | `/api/campaigns/applications/{applicationId}/activate` | CampaignApplicationController |
| PATCH | `/api/campaigns/applications/{applicationId}/cancel` | CampaignApplicationController |
| PATCH | `/api/campaigns/applications/{applicationId}/experience-confirm` | CampaignApplicationController |
| PATCH | `/api/campaigns/applications/{applicationId}/extension` | ParticipationChangeController |
| PATCH | `/api/campaigns/applications/{applicationId}/manage` | CampaignApplicationController |
| PATCH | `/api/campaigns/applications/{applicationId}/payback` | PurchaseReviewController |
| PATCH | `/api/campaigns/applications/{applicationId}/reject` | CampaignApplicationController |
| PATCH | `/api/campaigns/applications/{applicationId}/select` | CampaignApplicationController |
| PATCH | `/api/campaigns/applications/{applicationId}/visit-reservation/confirm` | ParticipationController |
| PATCH | `/api/campaigns/applications/{applicationId}/visit-reservation/reject` | ParticipationController |
| PATCH | `/api/campaigns/configured/{campaignId}` | ConfiguredCampaignController |
| POST | `/api/campaigns/ai/draft` | CampaignDraftController |
| POST | `/api/campaigns/applications/{applicationId}/cancel-requests` | ParticipationChangeController |
| POST | `/api/campaigns/applications/{applicationId}/extension` | ParticipationChangeController |
| POST | `/api/campaigns/applications/{applicationId}/extensions` | ParticipationChangeController |
| POST | `/api/campaigns/applications/{applicationId}/penalty` | ParticipationController |
| POST | `/api/campaigns/applications/{applicationId}/purchase-proof` | PurchaseReviewController |
| POST | `/api/campaigns/applications/{applicationId}/self-cancel` | ParticipationChangeController |
| POST | `/api/campaigns/applications/{applicationId}/visit-reservation` | ParticipationController |
| POST | `/api/campaigns/applications/{applicationId}/withdraw` | ParticipationChangeController |
| POST | `/api/campaigns/configured` | ConfiguredCampaignController |
| POST | `/api/campaigns/{campaignId}/applications` | CampaignApplicationController |
| POST | `/api/campaigns/{campaignId}/presentation/detail-image` | CampaignPresentationController |
| POST | `/api/campaigns/{campaignId}/presentation/representative-image` | CampaignPresentationController |
| PUT | `/api/campaigns/applications/{applicationId}/rating` | ParticipationController |
| PUT | `/api/campaigns/applications/{applicationId}` | CampaignApplicationController |
| PUT | `/api/campaigns/{campaignId}/application-form` | CampaignApplicationController |
| PUT | `/api/campaigns/{campaignId}/eligibility-requirement` | CampaignEligibilityRequirementController |
| PUT | `/api/campaigns/{campaignId}/presentation/detail-images/order` | CampaignPresentationController |
| PUT | `/api/campaigns/{campaignId}/presentation/location` | CampaignPresentationController |
| PUT | `/api/campaigns/{campaignId}/purchase-review` | PurchaseReviewController |
| PUT | `/api/campaigns/{campaignId}/shipping` | CampaignShippingController |

## cancel-requests (1개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/cancel-requests/{requestId}/evidence` | ParticipationChangeController |

## chats (11개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/chats/stream` | ChatController |
| GET | `/api/chats/unread-count` | ChatController |
| GET | `/api/chats/{roomId}/attachments/{messageId}` | ChatController |
| GET | `/api/chats/{roomId}/messages` | ChatController |
| GET | `/api/chats/{roomId}/search` | ChatController |
| GET | `/api/chats` | ChatController |
| POST | `/api/chats/applications/{applicationId}` | ChatController |
| POST | `/api/chats/support` | ChatController |
| POST | `/api/chats/{roomId}/attachments` | ChatController |
| POST | `/api/chats/{roomId}/messages` | ChatController |
| POST | `/api/chats/{roomId}/typing` | ChatController |

## collaborations (24개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/collaborations/campaigns/{campaignId}` | CampaignManagementController |
| GET | `/api/collaborations/campaigns/open` | CollaborationController |
| GET | `/api/collaborations/campaigns/search` | CollaborationController |
| GET | `/api/collaborations/campaigns/seller` | CollaborationController |
| GET | `/api/collaborations/campaigns/{campaignId}/contact` | CampaignManagementController |
| GET | `/api/collaborations/campaigns/{campaignId}/purchase-review` | PurchaseReviewController |
| GET | `/api/collaborations/campaigns/{campaignId}/recruitment` | CampaignManagementController |
| GET | `/api/collaborations/campaigns/{campaignId}` | CampaignManagementController |
| GET | `/api/collaborations/mine` | CollaborationController |
| GET | `/api/collaborations/performance/mine` | CollaborationController |
| GET | `/api/collaborations/performance/seller` | CollaborationController |
| GET | `/api/collaborations/seller` | CollaborationController |
| PATCH | `/api/collaborations/campaigns/{campaignId}/close` | CampaignManagementController |
| PATCH | `/api/collaborations/campaigns/{campaignId}` | CampaignManagementController |
| PATCH | `/api/collaborations/{id}/accept` | CollaborationController |
| PATCH | `/api/collaborations/{id}/approve` | CollaborationController |
| PATCH | `/api/collaborations/{id}/decline` | CollaborationController |
| PATCH | `/api/collaborations/{id}/end` | CollaborationController |
| PATCH | `/api/collaborations/{id}/reject` | CollaborationController |
| POST | `/api/collaborations/campaigns/{campaignId}/apply` | CollaborationController |
| POST | `/api/collaborations/campaigns` | CollaborationController |
| POST | `/api/collaborations/proposals` | CollaborationController |
| POST | `/api/collaborations/referrals/{code}/click` | CollaborationController |
| PUT | `/api/collaborations/campaigns/{campaignId}/contact` | CampaignManagementController |

## community (7개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/community/comments/{commentId}` | CommunityController |
| DELETE | `/api/community/posts/{postId}` | CommunityController |
| GET | `/api/community/posts/{postId}` | CommunityController |
| GET | `/api/community/posts` | CommunityController |
| POST | `/api/community/posts/{postId}/comments` | CommunityController |
| POST | `/api/community/posts` | CommunityController |
| PUT | `/api/community/posts/{postId}` | CommunityController |

## creators (5개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/creators/me` | CreatorController |
| GET | `/api/creators/{id}` | CreatorController |
| GET | `/api/creators` | CreatorController |
| POST | `/api/creators` | CreatorController |
| PUT | `/api/creators/me` | CreatorController |

## email-verifications (3개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/email-verifications/status` | EmailVerificationController |
| POST | `/api/email-verifications/confirm` | EmailVerificationController |
| POST | `/api/email-verifications/requests` | EmailVerificationController |

## inquiries (5개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/inquiries/admin` | InquiryController |
| GET | `/api/inquiries/mine` | InquiryController |
| PATCH | `/api/inquiries/{inquiryId}/answer` | InquiryController |
| PATCH | `/api/inquiries/{inquiryId}/close` | InquiryController |
| POST | `/api/inquiries` | InquiryController |

## members (22개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/members/me/addresses/{addressId}` | MemberAddressController |
| DELETE | `/api/members/me/avatar` | MemberAvatarController |
| DELETE | `/api/members/me/favorite-campaigns/{campaignId}` | CampaignFavoriteController |
| GET | `/api/members/admin` | MemberController |
| GET | `/api/members/me/activity` | ParticipationController |
| GET | `/api/members/me/addresses` | MemberAddressController |
| GET | `/api/members/me/favorite-campaigns/ids` | CampaignFavoriteController |
| GET | `/api/members/me/favorite-campaigns` | CampaignFavoriteController |
| GET | `/api/members/me/password-capability` | MemberController |
| GET | `/api/members/me/withdrawal` | MemberController |
| GET | `/api/members/me` | MemberController |
| GET | `/api/members/{memberId}/avatar` | MemberAvatarController |
| PATCH | `/api/members/admin/{memberId}/status` | MemberController |
| PATCH | `/api/members/me/addresses/{addressId}/default` | MemberAddressController |
| PATCH | `/api/members/me/password` | MemberController |
| POST | `/api/members/me/addresses` | MemberAddressController |
| POST | `/api/members/me/withdrawal` | MemberController |
| POST | `/api/members/signup` | MemberController |
| PUT | `/api/members/me/addresses/{addressId}` | MemberAddressController |
| PUT | `/api/members/me/avatar` | MemberAvatarController |
| PUT | `/api/members/me/favorite-campaigns/{campaignId}` | CampaignFavoriteController |
| PUT | `/api/members/me` | MemberController |

## notices (2개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/notices/{id}` | NoticeController |
| GET | `/api/notices` | NoticeController |

## notifications (4개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/notifications/unread-count` | NotificationController |
| GET | `/api/notifications` | NotificationController |
| PATCH | `/api/notifications/read-all` | NotificationController |
| PATCH | `/api/notifications/{notificationId}/read` | NotificationController |

## orders (6개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/orders/mine` | OrderController |
| GET | `/api/orders/seller` | OrderController |
| GET | `/api/orders/{id}` | OrderController |
| PATCH | `/api/orders/{id}/cancel` | OrderController |
| POST | `/api/orders` | OrderController |
| PUT | `/api/orders/{id}/receiver` | OrderController |

## payments (5개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/payments/mine` | PaymentController |
| PATCH | `/api/payments/{paymentId}/approve` | PaymentController |
| PATCH | `/api/payments/{paymentId}/fail` | PaymentController |
| PATCH | `/api/payments/{paymentId}/refund` | PaymentController |
| POST | `/api/payments` | PaymentController |

## phone-verifications (3개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/phone-verifications/status` | PhoneVerificationController |
| POST | `/api/phone-verifications/confirm` | PhoneVerificationController |
| POST | `/api/phone-verifications/requests` | PhoneVerificationController |

## preorders (15개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/preorders/{id}` | PreorderController |
| GET | `/api/preorders/browse` | PreorderController |
| GET | `/api/preorders/mine` | PreorderController |
| GET | `/api/preorders/open` | PreorderController |
| GET | `/api/preorders/{id}` | PreorderController |
| PATCH | `/api/preorders/{id}/cancel` | PreorderController |
| PATCH | `/api/preorders/{id}/close` | PreorderController |
| PATCH | `/api/preorders/{id}/complete` | PreorderController |
| PATCH | `/api/preorders/{id}/finalize` | PreorderController |
| PATCH | `/api/preorders/{id}/open` | PreorderController |
| PATCH | `/api/preorders/{id}/production` | PreorderController |
| PATCH | `/api/preorders/{id}/schedule` | PreorderController |
| PATCH | `/api/preorders/{id}/shipping` | PreorderController |
| POST | `/api/preorders` | PreorderController |
| PUT | `/api/preorders/{id}` | PreorderController |

## products (12개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/products/variants/{variantId}` | ProductController |
| DELETE | `/api/products/{id}` | ProductController |
| GET | `/api/products/mine` | ProductController |
| GET | `/api/products/{id}/variants` | ProductController |
| GET | `/api/products/{id}` | ProductController |
| PATCH | `/api/products/variants/{variantId}/restock` | ProductController |
| PATCH | `/api/products/variants/{variantId}/safety-stock` | ProductController |
| POST | `/api/products/{id}/thumbnail` | ProductController |
| POST | `/api/products/{id}/variants` | ProductController |
| POST | `/api/products` | ProductController |
| PUT | `/api/products/variants/{variantId}` | ProductController |
| PUT | `/api/products/{id}` | ProductController |

## reports (1개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| POST | `/api/reports` | ReportController |

## sellers (4개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/sellers/dashboard` | SellerDashboardController |
| GET | `/api/sellers/me/unselected-campaigns` | ParticipationChangeController |
| GET | `/api/sellers/me` | SellerProfileController |
| POST | `/api/sellers/apply` | SellerProfileController |

## settlements (6개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/settlements/mine` | SettlementController |
| GET | `/api/settlements` | SettlementController |
| PATCH | `/api/settlements/{settlementId}/cancel` | SettlementController |
| PATCH | `/api/settlements/{settlementId}/confirm` | SettlementController |
| PATCH | `/api/settlements/{settlementId}/pay` | SettlementController |
| POST | `/api/settlements` | SettlementController |

## shipments (6개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/shipments/buyer` | ShippingController |
| GET | `/api/shipments/mine` | ShippingController |
| PATCH | `/api/shipments/{shippingId}/deliver` | ShippingController |
| PATCH | `/api/shipments/{shippingId}/prepare` | ShippingController |
| PATCH | `/api/shipments/{shippingId}/ship` | ShippingController |
| POST | `/api/shipments/orders/{orderId}` | ShippingController |

## users (11개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/users/me/channel-connections/{provider}` | ChannelConnectionController |
| GET | `/api/users/me/channel-connections/{provider}/bio-code` | ChannelConnectionController |
| GET | `/api/users/me/channel-connections` | ChannelConnectionController |
| GET | `/api/users/me/channel-profile` | UserChannelProfileController |
| POST | `/api/users/me/channel-connections/{provider}/bio-code/verify` | ChannelConnectionController |
| POST | `/api/users/me/channel-connections/{provider}/bio-code` | ChannelConnectionController |
| POST | `/api/users/me/channel-connections/{provider}/complete` | ChannelConnectionController |
| POST | `/api/users/me/channel-connections/{provider}/manual` | ChannelConnectionController |
| POST | `/api/users/me/channel-connections/{provider}/start` | ChannelConnectionController |
| POST | `/api/users/me/channel-profile/naver-blog-visitors` | UserChannelProfileController |
| PUT | `/api/users/me/channel-profile` | UserChannelProfileController |

## visits (1개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| POST | `/api/visits` | SiteVisitController |
