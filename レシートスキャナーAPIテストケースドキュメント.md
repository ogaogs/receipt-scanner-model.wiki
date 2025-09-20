## 概要

このドキュメントは、レシートスキャナーAPIのテストケースについて説明します。テストは`test_main.py`で実装されており、APIの動作を包括的に検証しています。

## テスト環境

- **テストフレームワーク**: pytest
- **HTTPクライアント**: FastAPI TestClient
- **モックライブラリ**: pytest-mock

## テストケース一覧

### 1. 基本機能テスト

#### 1.1 ルートエンドポイントテスト
- **テスト関数**: `test_root`
- **目的**: APIのバージョン情報が正しく返されることを確認
- **期待値**: pyproject.tomlのバージョン情報と一致すること

#### 1.2 正常なレシート解析処理
- **テスト関数**: `test_receipt_analyze_success`
- **目的**: 正常なレシート解析のフローが動作することを確認
- **モック対象**:
  - S3Clientのdownload_image_by_filename
  - get_receipt_detail関数
- **期待値**: ステータスコード200、レシート解析結果の正しい返却

#### 1.3 余分なフィールドを含むリクエスト
- **テスト関数**: `test_receipt_analyze_with_extra_fields`
- **目的**: 仕様にない余分なフィールドが含まれても正常処理されることを確認
- **期待値**: ステータスコード200、正常な処理継続

### 2. 入力検証テスト（TestInputValidationクラス）

#### 2.1 必須フィールドのテスト
- **テスト関数**: `test_missing_filename_field`
- **目的**: filenameフィールドが欠落した場合のバリデーション
- **期待値**: ステータスコード422、適切なエラーメッセージ

#### 2.2 空文字列のテスト
- **テスト関数**: `test_empty_filename`
- **パラメータ**: 空文字列、スペースのみの文字列
- **目的**: 空のファイル名に対するバリデーション
- **期待値**: ステータスコード422

#### 2.3 null値のテスト
- **テスト関数**: `test_null_filename`
- **目的**: null値が渡された場合のバリデーション
- **期待値**: ステータスコード422

#### 2.4 不正な型のテスト
- **テスト関数**: `test_invalid_filename_type`
- **パラメータ**: 数値、配列、オブジェクト、真偽値など
- **目的**: 文字列以外の型に対するバリデーション
- **期待値**: ステータスコード422

#### 2.5 JSONフォーマットのテスト
- **テスト関数**: `test_invalid_json_format`
- **目的**: 不正なJSONフォーマットに対する処理
- **期待値**: ステータスコード422

#### 2.6 Content-Typeのテスト
- **テスト関数**: `test_invalid_content_type`
- **目的**: 不正なContent-Typeヘッダーに対する処理
- **期待値**: ステータスコード422

#### 2.7 セキュリティテスト
- **テスト関数**: `test_dangerous_filename_patterns`
- **パラメータ**: 
  - パストラバーサル攻撃パターン (`../../../etc/passwd`)
  - コマンドインジェクション (`file|rm -rf /`)
  - ヌル文字インジェクション (`file\x00.jpg`)
  - Windows予約語 (`CON`, `aux.jpg`)
  - 制御文字 (`file\n.jpg`)
- **目的**: 悪意のあるファイル名パターンの検出
- **期待値**: ステータスコード422

### 3. S3エラーハンドリングテスト（TestS3ErrorHandlingクラス）

#### 3.1 S3BadRequest例外
- **テスト関数**: `test_s3_bad_request_exception`
- **目的**: S3の不正リクエストエラーの処理
- **期待値**: ステータスコード500、サーバーエラーメッセージ

#### 3.2 S3NotFound例外
- **テスト関数**: `test_s3_not_found_exception`
- **目的**: S3でファイルが見つからない場合の処理
- **期待値**: ステータスコード404、ファイル未発見メッセージ

#### 3.3 S3ServiceUnavailable例外
- **テスト関数**: `test_s3_service_unavailable_exception`
- **目的**: S3サービス利用不可エラーの処理
- **期待値**: ステータスコード503、サービス利用不可メッセージ

#### 3.4 S3Forbidden例外
- **テスト関数**: `test_s3_forbidden_exception`
- **目的**: S3アクセス権限エラーの処理
- **期待値**: ステータスコード500、権限エラーメッセージ

#### 3.5 S3InternalServerError例外
- **テスト関数**: `test_s3_internal_service_error_exception`
- **目的**: S3内部サーバーエラーの処理
- **期待値**: ステータスコード503、サービス利用不可メッセージ

#### 3.6 S3UnexpectedError例外
- **テスト関数**: `test_s3_unexpected_error_exception`
- **目的**: S3予期せぬエラーの処理
- **期待値**: ステータスコード500、一般的なエラーメッセージ

### 4. 内部サーバーエラーテスト（TestInternalServerErrorsクラス）

#### 4.1 予期せぬ例外
- **テスト関数**: `test_unexpected_exception`
- **目的**: 画像ダウンロード中の予期せぬ例外処理
- **期待値**: ステータスコード500、一般的なエラーメッセージ

#### 4.2 S3Client初期化失敗
- **テスト関数**: `test_s3_client_initialization_failure`
- **目的**: S3Clientの初期化失敗時の処理
- **期待値**: ステータスコード500、一般的なエラーメッセージ

#### 4.3 レシート解析失敗
- **テスト関数**: `test_get_receipt_detail_failure`
- **目的**: get_receipt_detail関数でのエラー処理
- **期待値**: ステータスコード500、一般的なエラーメッセージ

### 5. 例外ハンドラーの単体テスト（TestHandleReceiptExceptionクラス）

#### 5.1 ContentSizeError例外
- **テスト関数**: `test_handle_content_size_error`
- **目的**: ファイルサイズエラーの処理確認
- **期待値**: ステータスコード400、SIZE_ERRORコード

#### 5.2 InvalidContentTypeError例外
- **テスト関数**: `test_handle_invalid_content_type_error`
- **目的**: 不正なContent-Typeエラーの処理確認
- **期待値**: ステータスコード400、INVALID_TYPEコード

#### 5.3 S3NotFound例外
- **テスト関数**: `test_handle_s3_not_found`
- **目的**: S3ファイル未発見エラーの処理確認
- **期待値**: ステータスコード404、CLIENT_ERRORコード

#### 5.4 OpenAIResponseFormatError例外
- **テスト関数**: `test_handle_openai_response_format_error`
- **目的**: OpenAI応答フォーマットエラーの処理確認
- **期待値**: ステータスコード503、SERVER_ERRORコード

#### 5.5 サービス利用不可例外
- **テスト関数**: `test_handle_service_unavailable`
- **パラメータ**: S3ServiceUnavailable、S3InternalServerError、OpenAIServiceUnavailable
- **目的**: 各種サービス利用不可エラーの統一処理確認
- **期待値**: ステータスコード503、SERVER_ERRORコード

#### 5.6 認証エラー例外
- **テスト関数**: `test_handle_authentication_exception`
- **パラメータ**: S3Forbidden、OpenAIAuthenticationError
- **目的**: 認証関連エラーの処理確認
- **期待値**: ステータスコード500、権限エラーメッセージ

#### 5.7 その他の例外
- **テスト関数**: `test_handle_500_exception`
- **パラメータ**: S3UnexpectedError、OpenAIUnexpectedError、ValueError
- **目的**: 予期せぬ例外の処理確認
- **期待値**: ステータスコード500、一般的なエラーメッセージ

#### 5.8 ファイル名がNoneの場合
- **テスト関数**: `test_handle_exception_with_none_filename`
- **目的**: filename引数がNoneの場合の処理確認
- **期待値**: ステータスコード500、一般的なエラーメッセージ
